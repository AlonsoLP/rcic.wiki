# In-App Configuration Menu

RCIC includes a native overlay menu, allowing you to tweak parameters without connecting to a computer or editing Lua code. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/6c0a3e8f-e3e7-46f3-b6e6-452d6356f61f">
</p>

## Accessing the Menu
While the RCIC dashboard is running, **long-press your [MENU] button** (or the button you used to launch the script). 

* **Navigation:** Scroll through settings using the **Rotary Wheel** or **[+]** and **[-]** buttons.
* **Editing:** Press **[ENTER]** to select a value (the text will invert). Use the scroll wheel to adjust the value, then press **[ENTER]** to confirm or **[RTN]** to discard changes.
* **Saving:** Press **[RTN]** or long-press the **[MENU]** button to close the overlay. All changes are instantly saved to a persistent file (`/SCRIPTS/TELEMETRY/rcic.cfg`) on your SD card.

## Parameter Breakdown

| Setting | Description |
| :--- | :--- |
| **Update Rate** | The script's refresh cycle speed (e.g., `1.0s`). Lower values mean faster screen updates but demand more CPU load from the radio. |
| **Battery Alert** | Toggles the internal battery low-voltage logic `ON` or `OFF`. (Useful to disable while bench-testing or using simulators). |
| **Audio Alert** | Enables or disables voice readouts. When ON, the radio will speak the exact voltage out loud during an alarm. |
| **Alert Interval** | (Alert Interval). The minimum rest time (e.g., `20s`) between voice alarms to prevent audio saturation when hovering around a threshold. |
| **Alert Step** | The mandatory voltage drop required to trigger a *new* alarm. E.g., at `-0.10V`, if it warns you at 3.50V, it won't warn again until it hits 3.40V. |
| **Sag Limit** | **Anti-Sag Technology.** Defines an Amp threshold (e.g., `20A`). If the drone draws more than this amount, voltage alerts are temporarily suppressed, ignoring heavy throttle punch-outs. |
| **TX Alert** | Toggles the visual alarm for your radio's internal battery. |
| **Toast Time** | Sets how long on-screen popup notifications (like "** RESET **" or "** CAPTURE **") remain visible (e.g., `1.5s`). |
| **Battery MAH** | Define your battery's total capacity (e.g., `1500mAh`). This is critical for the BAT tab to accurately estimate remaining flight time. |
| **Min Sats** | The minimum threshold of locked satellites required to validate a GPS fix. If below this number, coordinates won't update and "WAITING GPS" flashes. |
| **Haptic** | Enables vibration pulses on supported radios as a supplementary alert channel alongside audio and visual indicators. |
| **Auto Tab** | Automatically switches to GPS (if fixed) or LOC (fallback) tab when telemetry is lost for quick drone finding. |
| **Arm SW** | Configures a radio switch to detect drone arm/disarmed status. |