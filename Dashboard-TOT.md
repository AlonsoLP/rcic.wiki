# 📈 Dashboard: TOT (Totals & Statistics)

The **TOT** tab acts as your flight's "black box." It records the absolute extremes of your current flight session. 

*(Note: Always press **[ENTER]** on this tab to manually reset all counters after swapping to a fresh battery).*

## Session Analytics
* **MIN V (Minimum Voltage):** The absolute lowest single-cell voltage recorded. This is the ultimate truth of your battery abuse—if this number is dangerously low, you are pushing your packs too hard during punch-outs.
* **MAX AMP (Maximum Current):** The peak electrical load drawn by your ESCs/motors.
* **MAX ALT (Maximum Altitude):** The highest vertical point reached from your arming location.
* **MAX SPD (Maximum Speed):** Your absolute top ground speed achieved during the flight (measured in km/h).
* **DIST (Odometry):** The total distance traveled. RCIC uses an equirectangular distance approximation algorithm (highly accurate for RC flight distances) to map every coordinate change into total meters or kilometers flown.
* **DRAIN:** Your total consumed capacity (mAh or %). This is critical to ensure you aren't draining more than 80% of your LiPo's rated capacity.

## Link Health Diagnostics
* **FLT TIME:** The total active time the telemetry link has been alive and receiving data.
* **MIN LQ (Minimum Link Quality):** The lowest percentage your RC control link dropped to during the flight. *This is your best indicator of range limits. If your Min LQ dropped below 50%, you were nearing a failsafe!*
