# In-App Configuration Menu

RCIC includes a native overlay menu, allowing you to tweak parameters without connecting to a computer or editing Lua code. 

## Accessing the Menu
While the RCIC dashboard is running, **long-press your [MENU] button** (or the button you used to launch the script). 

* **Navigation:** Scroll through settings using the **Rotary Wheel** or **[+]** and **[-]** buttons.
* **Editing:** Press **[ENTER]** to select a value (the text will invert). Use the scroll wheel to adjust the value, then press **[ENTER]** or **[RTN]** to confirm.
* **Saving:** Long-press the **[MENU]** button again to close the overlay. All changes are instantly saved to a persistent file (`/SCRIPTS/TELEMETRY/rcic.cfg`) on your SD card.

## Parameter Breakdown

| Setting | Description |
| :--- | :--- |
| **UPDATE RATE** | The script's refresh cycle speed (e.g., `1.0s`). Lower values mean faster screen updates but demand more CPU load from the radio. |
| **BAT ALERT** | Toggles the internal battery low-voltage logic `ON` or `OFF`. (Useful to disable while bench-testing or using simulators). |
| **AUDIO** | Enables or disables voice readouts. When ON, the radio will speak the exact voltage out loud during an alarm. |
| **ALERT INT.** | (Alert Interval). The minimum rest time (e.g., `20s`) between voice alarms to prevent audio saturation when hovering around a threshold. |
| **ALERT STEP** | The mandatory voltage drop required to trigger a *new* alarm. E.g., at `-0.10V`, if it warns you at 3.50V, it won't warn again until it hits 3.40V. |
| **SAG LIMIT** | **Anti-Sag Technology.** Defines an Amp threshold (e.g., `20A`). If the drone draws more than this amount, voltage alerts are temporarily suppressed, ignoring heavy throttle punch-outs. |
| **TX ALERT** | Toggles the visual alarm for your radio's internal battery. |
| **TOAST TIME** | Sets how long on-screen popup notifications (like "** RESET **" or "** CAPTURE **") remain visible (e.g., `1.5s`). |
| **BAT MAH** | Define your battery's total capacity (e.g., `1500mAh`). This is critical for the BAT tab to accurately estimate remaining flight time. |
| **MIN SATS** | The minimum threshold of locked satellites required to validate a GPS fix. If below this number, coordinates won't update and "WAITING GPS" flashes. |
