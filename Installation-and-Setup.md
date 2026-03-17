# Installation & Setup

Getting RCIC running on your radio takes just a couple of minutes. 

## Requirements
* **Firmware:** EdgeTX version 2.9 or higher (required for Lua 5.3 bitwise operations used in the QR code generator).
* **Telemetry:** A working telemetry link between your receiver and radio (ELRS, Crossfire, FrSky, etc.) with basic sensors discovered (RxBt, GPS, Alt, etc.).

## Step-by-Step Installation
1. **Download the Script:** Download the `rcic.lua` file from the latest release in this repository.
2. **Mount SD Card:** Connect your radio to your computer via USB and select **USB Storage (SD Card)** mode.
3. **Copy File:** Navigate to the `SCRIPTS/TELEMETRY` folder on your radio's SD card and drop `rcic.lua` inside. *(Note: The configuration file `rcic.cfg` will be automatically generated the first time you use the in-app menu).*
4. **Eject:** Safely eject the radio from your computer and unplug the USB cable.
5. **Configure Model:** On your radio, press the **[MDL]** button to enter your active model's configuration menu.
6. **Assign Screen:** Press **[PAGE>]** to navigate to the **TELEMETRY** (or **DISPLAYS**) page.
7. **Set Layout:** Scroll down to *Screen 1*. Change the layout type from *Nums/Bars* to **Script**, and select `rcic` from the adjacent dropdown menu.

## Launching the Dashboard
Return to your radio's main screen. Long-press your configured telemetry button (usually the **[TELE]** or **[PAGE]** button) to execute the script and open the dashboard.

To navigate between tabs, use the **Rotary Wheel**, the **[+] / [-]** buttons, or tap the screen directly if your radio is touch-enabled.