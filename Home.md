# Welcome to the RC Info Center (RCIC) Wiki

**RC Info Center (RCIC)** is a highly optimized, full-featured telemetry script designed specifically for EdgeTX 2.9+ transmitters. It transforms your radio's screen into a powerful, tabbed flight dashboard.

## Design Philosophy
RCIC was built from the ground up to respect the constrained hardware of STM32 processors found in modern radios. To ensure zero lag and maintain a high refresh rate, the script utilizes:
* **Precalculated Routines:** Variables and absolute screen coordinates are cached in memory during initialization.
* **Ultra-low Garbage Collection (GC):** Systematic removal of unnecessary string concatenations inside drawing loops.
* **Native Lua 5.3 Bitwise Operations:** The local QR Code generation relies entirely on pure math and static bitmasks without invoking external libraries or heavy RAM overhead.

## Core Capabilities
* **Dynamic Tabbed Interface:** Switch smoothly between Battery (BAT), Navigation (GPS), Statistics (TOT), and Locator (LOC) views.
* **Intelligent Battery Management:** Real-time cell detection, Anti-Sag filtering, and dynamic flight time estimation.
* **Offline Recovery Tools:** Built-in Open Location Code (Plus Codes) and `geo:` URI QR Code generation to find your model without an internet connection on the controller.
* **Drone Locator:** An acoustic and visual RSSI tracker (Geiger-counter style) compatible with ELRS, Crossfire, and FrSky.
* **On-the-fly Configuration:** A built-in overlay menu to tweak alarm thresholds, update rates, and interface settings directly from the radio.

**Ready to start?** Head over to the [[Installation & Setup|Installation and Setup]] page.
