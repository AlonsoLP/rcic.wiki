# 🛰️ Dashboard: GPS (Navigation & Recovery)

The **GPS** tab is essential for long-range flying, cinematic cruising, and worst-case scenario recovery. It turns your radio into a reliable offline navigation tool.

<p align="center">
  <img src="https://github.com/user-attachments/assets/85184742-3bdd-45ca-a68e-ef6ee8d3d303">
</p>

## Core Features
* **High-Precision Coordinates:** Displays Latitude and Longitude with strict 6-decimal precision. RCIC includes logic to filter out impossible "teleport jumps" or cold-start `0,0` coordinates, ensuring your data is always valid.
* **Variometer (VSpd):** Displays your vertical speed (climb/descent rate) in m/s. It pulls data directly from flight controller sensors, or calculates it mathematically via altitude deltas. *This is vital if you lose video feed and need to know if your drone is falling or maintaining altitude.*
* **Plus Code (OLC):** Converts your GPS coordinates into an 11-character Open Location Code (e.g., `8FRCGP22+WH`). This is incredibly useful if you need to dictate your location over an analog radio channel to a spotter.
* **Signal Loss Protection:** If your receiver loses connection or power fails, RCIC immediately draws a thick bounding box around the screen. It freezes the last known good coordinates in memory, ensuring you don't lose your drone's last position.
* **Quick Capture:** Press **[ENTER]** to trigger your radio's native screenshot function, instantly saving a `.bmp` image of your coordinates to your SD card.

## 📷 Native Offline QR Code Generator
RCIC features a highly optimized, native Lua QR code generator (Version 2-L matrix). 
Scanning the QR code on your radio's screen with any standard smartphone camera will instantly open Google Maps or Apple Maps to the exact crash site via a `geo:lat,lon` URI. 

**Why is this special?** It requires absolutely no internet connection on your radio, and it uses advanced Reed-Solomon error correction. Even if your radio screen has glare or scratches, your phone will read it perfectly.
