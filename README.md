# Satellite Tracker (ESP32 T-Display S3)

A portable satellite tracking and visualisation device built around the **ESP32 T-Display S3**, combining real-time orbital prediction, 2D/3D visualisation, IMU heading, and optional GPS-derived time and location.

Designed primarily for **field use**, where reliable time, clean RF behaviour, and stable rendering matter more than raw update rate.

---

## Features

 **Real-time satellite tracking**
  - SGP4 propagation from TLE data
  - Next-pass prediction
  - Visibility, azimuth, elevation, and max-elevation display

- **2D and 3D visualisation**
  - Ground track view
  - Globe (Earth) view with live satellite position
  - Right-hand info panel with pass details

- **IMU-assisted orientation**
  - Heading stabilisation
  - Smooth aim guidance

- **Robust time handling**
  - Wi-Fi + NTP when available
  - Automatic GPS UTC fallback when offline

- **Optional GPS integration**
  - Automatic observer location update
  - Quality-gated fixes (HDOP, satellite count)
  - Throttled updates for stationary operation

- **Portable-first design**
  - Optimised for battery operation
  - USB noise-aware GPS handling
  - Minimal redraw strategy to prevent flicker

---

## Hardware

### Core platform
- **ESP32 T-Display S3** (Touch and non-Touch variants supported)
- Integrated TFT display

### Optional peripherals
- **GPS module** (u-blox NEO-6M / NEO-7M class)
- **IMU** (e.g. BNO055 or equivalent)

---

## GPS Notes (Important)

### Supported GPS modules
- u-blox **NEO-6M**
- u-blox **NEO-7M**

Both work with standard NMEA output and 3.3 V logic.

### Power and RF considerations
- GPS works **best on battery power**
- USB power introduces significant RF noise and may:
  - prevent satellite fixes
  - degrade HDOP
  - cause fix instability

**Recommendation:**
- Power GPS from **3V3**
- Add local decoupling at the GPS module:
  - 100–220 µF electrolytic
  - 0.1 µF ceramic

### GPS update strategy
Because the unit is typically stationary:
- Observer location updates are **throttled** (default: once per minute)
- Optional minimum-movement threshold prevents jitter
- Site updates only occur when fix quality is good

This avoids unnecessary redraws and pass recalculations.

---

## Display Architecture

To keep the UI stable and flicker-free:

- Static UI elements are drawn **once**
- Dynamic values are line-cached and only redrawn when changed
- The 3D globe info panel uses a **static + incremental update** approach

This prevents flashing when background calculations or GPS updates occur.

---

## Build Notes

- Arduino framework
- Uses:
  - `TinyGPSPlus` for NMEA parsing
  - `TFT_eSPI` for display
- UART pins for GPS are configurable (RX-only supported)

---

## Known Behaviour

- GPS fixes may fail when powered from USB due to RF noise  
  → This is expected and not a software fault.
- Initial GPS cold start can take several minutes outdoors.
- Indoor fixes are unreliable by design.

---

## Project Status

This project is actively developed and tuned for **real-world field use**, not just bench testing.  
Stability, clarity, and predictable behaviour are prioritised over maximum update frequency.

---

## Licence

MIT (or update as appropriate)

---

## Acknowledgements

- u-blox GNSS documentation
- TinyGPSPlus by Mikal Hart
- SGP4 reference implementations
