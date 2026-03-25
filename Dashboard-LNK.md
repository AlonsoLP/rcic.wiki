
# 📶 Dashboard: LNK (Link Quality)

The **LNK** tab is a deep-dive diagnostic panel for your radio frequency link. It automatically adapts its layout depending on the RC protocol you are flying.

## Multi-Protocol Adaptive Layout
RCIC detects your active sensors and tailors the screen to provide the most relevant data:
* **ELRS & Crossfire Mode:** If advanced sensors are detected, the screen populates with a rich dataset:
  * **RQly:** Receive Link Quality (0-100%). Displayed in a massive, centered font.
  * **TQly:** Transmit Link Quality.
  * **Antenna RSSI:** Independent `1RSS` and `2RSS` values (in dBm) for true diversity setups.
  * **SNR:** Signal-to-Noise Ratio (in dB).
  * **RFMD:** Current packet rate (e.g., `250Hz`).
  * **TXP:** Active transmit power output from your module (in `mW`).
* **Classic Mode (FrSky/Standard):** If using traditional protocols, the UI gracefully degrades, hiding the advanced ELRS metrics and focusing purely on standard `RSSI` and Transmit Power.

## Visual Warnings & Bar
* **Critical Threshold Alerts:** If your primary Link Quality (`RQly` or `RSSI`) drops below 70%, the main value will blink in inverted colors, alerting you to turn around before a failsafe occurs.
* **Signal Bar:** A horizontal fill bar spans the bottom of the screen, providing a quick visual representation of your 0-100% link strength at a glance.