# 📡 Dashboard: LOC (Drone Locator)

Lost your quad in tall grass, a cornfield, or thick brush? The **LOC** tab is a dedicated directional tracking tool that uses your receiver's RSSI signal strength to guide you right to it.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9da64922-fe4e-4239-a54b-b3af538cc1aa">
</p>

## How to Use the Locator
Navigate to the LOC tab and press **[ENTER]** to activate the tracker. As you physically move with your radio, RCIC will analyze the signal updates.

* **Audio Tracker (Geiger-Counter):** RCIC emits dynamic acoustic beeps. As the signal improves (meaning you are walking in the right direction), the beeps speed up and the pitch shifts higher, exactly like a Geiger counter.
* **Haptic Feedback:** Need to track in a noisy environment? Activate **Haptic** option in [[Configuration Menu]] to toggle physical controller vibrations that match the tracking beeps.
* **Visual Interface:** The screen displays the raw dBm signal, the transmit power (mW), and a calculated percentage (0% to 100%) visualized by a segmented bar graph (with "Peak Mark") that fills up as you approach the model.

## 🕵️‍♂️ Pro-Tips for Directional Tracking
1. **Disable Dynamic Power:** For the locator to work accurately, you must disable "Dynamic Power" on your TX module (especially crucial for ExpressLRS). A fixed output power provides a steady, reliable signal gradient to track.
2. **The "Body Block" Technique:** Radio waves are absorbed by the human body. Hold your radio close to your chest and slowly turn around in a circle. When the signal drops significantly, your body is blocking the receiver—meaning the drone is directly behind you!
3. **Cross-Protocol Support:** The locator mathematically adapts its scale depending on your link. It automatically shifts baseline expectations whether you are using ELRS (which goes down to -115dBm) or traditional FrSky/Crossfire telemetry.
