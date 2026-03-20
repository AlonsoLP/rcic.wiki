# 🔋 Dashboard: BAT (Battery Monitoring)

The **BAT** tab is your propulsion system's command center. RCIC does much more than just read voltage; it actively analyzes your battery's health in real-time to prevent unexpected power losses.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f4148f3f-0a61-4153-87d7-569a8c24495b">
</p>

## Core Features
* **Total Voltage (RxBt) & Cell Voltage (VCELL):** Read total pack voltage in giant, easy-to-glance font. The script autonomously detects your cell count (e.g., 4S, 6S) with a smart 0.05V margin, ensuring fully charged packs are calculated correctly without jumping to the wrong cell count.
* **Dynamic Chemistry Selector:** Press **[ENTER]** on this screen to cycle through battery profiles. This instantly adjusts the visual percentage bar and the threshold for low-voltage alarms:
  * **LiPo:** Min 3.2V / Max 4.2V
  * **LiHV:** Min 3.2V / Max 4.35V
  * **LiIon:** Min 2.8V / Max 4.2V
* **Flight Time Estimator (`~m`):** By reading your real-time current draw (Amps) and cross-referencing it with your configured battery capacity (mAh) and current voltage, RCIC estimates your remaining flight time in minutes. *(Pro Tip: Make sure to accurately set your `BAT MAH` in the config menu for this to work flawlessly).*
* **Drone & TX Battery Warning:** Monitors your drone and radio internal battery. If voltage drops below your customized safe limit, it will flash with inverted colors (with audio and haptic if configured and supported) to warn you.

## 🛡️ Anti-Sag Technology (Smart Alarms)
One of RCIC's most advanced features is **Anti-Sag**. 
When you do an aggressive throttle punch-out, your battery voltage naturally sags due to the high electrical load. Standard telemetry scripts will panic and scream "Low Battery" during these maneuvers, creating false alarms. 

RCIC monitors the instant current flow (Amps). If the draw exceeds your configured `SAG LIMIT`, the script intelligently suppresses the voltage alarm. It knows the voltage drop is due to load, not a depleted battery, keeping your audio alerts clean and trustworthy.
