# 📈 Dashboard: TOT (Totals & Statistics)

The **TOT** tab acts as your flight's "black box." It records the absolute extremes of your current flight session. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/89e6f037-4b86-4a1c-a0d2-6e8343a1fd2b">
</p>

*(Note: Always press **[ENTER]** on this tab to manually reset all counters after swapping to a fresh battery).*

## Session Analytics
* **MIN V (Minimum Voltage):** The absolute lowest single-cell voltage recorded. This is the ultimate truth of your battery abuse—if this number is dangerously low, you are pushing your packs too hard during punch-outs.
* **MAX AMP (Maximum Current):** The peak electrical load drawn by your ESCs/motors.
* **MAX ALT (Maximum Altitude):** The highest vertical point reached from your arming location.
* **DIST (Odometry):** The total distance traveled. RCIC uses an equirectangular distance approximation algorithm (highly accurate for RC flight distances) to map every coordinate change into total meters or kilometers flown.
* **MAX SPD (Maximum Speed):** Your absolute top ground speed achieved during the flight (measured in km/h).
* **MAX SATS (Maximum Satellites):** Peak GPS satellite count locked during flight—higher is better for position accuracy.
* **DRAIN:** Your total consumed capacity (mAh or %). This is critical to ensure you aren't draining more than 80% of your LiPo's rated capacity.
* **FLT (Flight Time):** The total active time from arming to disarm.
* **MIN LQ (Minimum Link Quality):** The lowest percentage your RC control link dropped to during the flight. *This is your best indicator of range limits. If your Min LQ dropped below 50%, you were nearing a failsafe!*
* **EFF (Efficiency):** mAh consumed per km flown (or mi). 500m min for valid efficiency.