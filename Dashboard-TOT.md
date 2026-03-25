# 📈 Dashboard: TOT (Totals & Statistics)

The **TOT** tab acts as your flight's summary board. It records the absolute extremes of your current flight session, allowing you to review your system's performance after landing.

*(Note: Always press **[ENTER]** on this tab to manually reset all counters after swapping to a fresh battery).*

## Session Analytics
* **MIN V (Minimum Voltage):** The absolute lowest single-cell voltage recorded. This is the ultimate truth of your battery abuse—if this number drops dangerously low, your packs are sagging too much under load.
* **MAX AMP (Maximum Current):** The peak electrical load drawn by your motors during the flight.
* **MAX ALT (Maximum Altitude):** The highest vertical point reached from your arming location (in meters).
* **DIST (Odometry):** The total distance traveled. RCIC uses an equirectangular distance approximation algorithm to accurately map every coordinate change into total meters or kilometers flown.
* **MAX SPD (Maximum Speed):** Your absolute top ground speed achieved during the flight (in `km/h`).
* **MAX SATS (Maximum Satellites):** The peak GPS satellite count locked during flight.
* **DRAIN:** Your total consumed capacity (`mAh` or `%`).
* **FLT (Flight Time):** The total active time from arming to disarm.
* **MIN LQ (Minimum Link Quality):** The lowest percentage your RC control link dropped to. *If this dropped below 50%, you were nearing a failsafe!*
* **EFF (Efficiency):** Your overall average `mAh/km` for the entire flight.