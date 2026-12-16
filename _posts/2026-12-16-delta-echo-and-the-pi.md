---
layout: post
title: "Delta, Echo and the Pi: December Updates"
date: 2026-12-16
tags: [Aviation, DIY, ESP32, Raspberry Pi]
hero: /assets/images/adsb-receiver-ecam.png
hero_alt: The Raspberry Pi ADS-B receiver's 3.5-inch status screen in an Airbus ECAM colour scheme
---

The [Overhead Tracker](/blog/2026/03/10/overhead-tracker.html) has been running quietly for most of the year. This week I finally sat down and worked through the backlog: a rebuilt desk display (Delta), a bunch of reliability fixes for Echo, and a new status screen for the Raspberry Pi, which is now a proper ADS-B receiver.

Delta and the Pi now share a look borrowed from the Airbus ECAM: white labels, green values, cyan units, amber cautions, red warnings. It reads well from across the room and it makes problems obvious at a glance.

## The Pi: a home ADS-B receiver

The Pi 3B+ used to run the proxy. That moved to Railway a while ago, so the Pi got a new job. It now runs the [airplanes.live](https://airplanes.live) image with a Nooelec NESDR SMArt v5 on USB, decoding ADS-B with `readsb` and feeding FlightAware, Flightradar24 and airplanes.live. The code lives in its own repo, [adsb_receiver](https://github.com/greystoke1337/adsb_receiver).

<img src="/blog/assets/images/adsb-receiver-ecam.png" alt="ECAM-style status screen with HEALTH, RECEIVER, AIRCRAFT, NEAREST and FEEDS sections on a black background" loading="lazy">

### The status screen

The 3.5" TFT runs a single Python page that refreshes every 2 seconds:

- **HEALTH:** CPU temperature and load, memory, uptime and power state
- **RECEIVER:** messages per minute, signal and noise in dBFS, new tracks per minute
- **AIRCRAFT:** tracked count, furthest, highest and any emergency squawk
- **NEAREST:** the four closest aircraft with distance and altitude
- **FEEDS:** a dot per feeder, green when connected and amber when down

Altitudes show in feet below 10,000 ft (the Australian transition altitude) and as flight levels above it. The screen goes black from 23:00 to 06:00, and a tap toggles it either way.

The colours are fully saturated on purpose. This cheap TN panel has no gamma control, so any mixed colour washes out into mud.

### Chasing the freezes

The Pi kept freezing with nothing in the logs. `vcgencmd get_throttled` told the story: constant undervoltage, the CPU throttled to 600 MHz, and the SDR and Wi-Fi dropping out during brownouts. A better power supply is the real fix, but until then:

- A hardware watchdog reboots a frozen Pi within 15 seconds
- Logs persist across reboots, so I can see what happened before a crash
- The CPU is capped at 1.0 GHz, and Bluetooth and HDMI are off to save power

The status screen now shows the power state too. The header turns amber on undervoltage, so I don't have to SSH in to find out.

## Echo: local data and fewer reboots

Echo, the original 4" Freenove display, had a habit of showing NO DATA and rebooting when the sky got busy. The cause was simple. It read the whole `/flights` response into a heap String and cut it off at 20 KB. Busy skies over Sydney produce about 29 KB, so the JSON broke and the big allocation could run the heap dry.

The fix was on both sides:

- The proxy's `?limit` parameter now returns the N closest airborne aircraft, and Echo asks for 25
- Echo reads the body into a static buffer, checks it against Content-Length, then parses
- The SD cache stores the compact filtered JSON instead of the raw body

### Reading from the receiver

Since there's now a receiver in the house, Echo reads `aircraft.json` straight from `airplanes.local` over the LAN first. The Railway proxy, the direct APIs and the SD cache are fallbacks, in that order. While the receiver is up, Echo still calls the proxy once a minute, for routes and registrations that the raw feed doesn't carry (cached by callsign). The footer shows `SRC:LOCAL` when the data comes from home.

### Smaller fixes

- **Touch:** every refresh used to block the loop for around 10 seconds of TLS fetches, so about half the taps got dropped. Network I/O now runs on a core-0 task and the loop keeps polling touch.
- **Watchdog:** the WiFi-failed and location-not-found screens fed the 30 s watchdog every 100 s, so leaving them alone caused a reboot. Fixed.
- **Weather page:** bigger, higher-contrast layout with a size-7 clock and four tiles (humidity, wind, UV, tide) that read across a room.
- **OTA:** updates are now password-protected, and the upload pauses the network task so a slow transfer can't trip the watchdog.

<img src="/blog/assets/images/echo-wx-page.png" alt="Echo's new weather page: a large 06:47 clock, 26.5°C, feels like 28.0°C, clear sky, and tiles for humidity, wind, UV and tide" loading="lazy">

*The new weather page, rendered in the TFT preview tool from the repo.*

## Delta: an ECAM desk display

<img src="/blog/assets/images/delta-waveshare-3-49.jpg" alt="The Waveshare ESP32-S3-Touch-LCD-3.49 in its blue case, a wide 640x172 screen above three buttons and a speaker grille" loading="lazy">

*The board Delta runs on, in its case (photo: Waveshare).*

Delta is a [Waveshare ESP32-S3-Touch-LCD-3.49](https://www.waveshare.com/esp32-s3-touch-lcd-3.49.htm), a long, thin 640x172 touchscreen bar. It started out as a three-column dashboard. This week it became a set of ECAM-style pages that rotate every 15 seconds, built over five phases:

- **SRV:** proxy health, requests per minute, cache, errors, response time, memory and CPU. The alternate view draws the last hour of traffic as a bar chart.
- **TFC:** an Echo-style flight card for the nearest aircraft (callsign, airline, type, registration, route, phase, altitude, speed, distance). The alternate view lists the four closest.
- **WX:** local weather, with the location name in the title.
- **SYS:** stats from my PC (more on that below).
- **CAB and VIS:** a room sound meter in dB SPL and a 32-band music visualizer, using the board's built-in mics.

Swipe to change page, tap for the alternate view, hold to pin. A new aircraft overhead or an emergency squawk jumps to TFC for 20 seconds, unless a page is pinned. The header shows the page title, a caution memo and an NTP clock.

### PC stats over USB

The SYS page gets its data from a small Python companion app, Delta PC Stats. It reads CPU and GPU load, temperatures, RAM, VRAM, network and fan speeds (through psutil, NVML and LibreHardwareMonitor), and sends a line of JSON over USB serial. On Delta, a reader task on core 0 picks the lines up so they don't get lost while the main loop waits on HTTPS. When the PC goes quiet for 5 seconds, SYS shows NO DATA and drops out of the rotation.

The app sits in the Windows tray as a little delta triangle: green while sending, amber while looking for the board, grey when paused. It also releases the COM port during firmware uploads, so the two don't fight over it.

### Lessons from LVGL

Delta is the one display that uses LVGL (v9), and it pushed back a few times:

- **Memory pool:** the sound and visualizer pages created around 260 bar objects and ran out of LVGL's fixed 64 KB pool at boot. Each bar graph is now a single object that paints its own bars in the draw event.
- **Frame flush:** Delta runs the panel in landscape, so every frame has to be rotated before it is sent. I tried a ping-pong DMA setup to make page slides smoother. It froze Delta on the boot screen on some restarts, so I went back to a single buffer, but kept the rotation and byte swap in one pass straight into it.
- **Slides:** swipes slide the new page in over 250 ms. Rotation, tabs and auto calls switch instantly, which feels better than animating everything.

The sound pages are off by default for now (a single flag in `config.h`). They work, but I'd rather have the screen space for the pages I look at most.

## What's next

The Pi still needs a proper power supply. After that, I'd like Delta and Foxtrot to read from the local receiver the same way Echo does.

Everything is in the [tracker repo](https://github.com/greystoke1337/localized-air-traffic-tracker) and the [receiver repo](https://github.com/greystoke1337/adsb_receiver). MIT licensed, as always.
