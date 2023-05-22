1. **BLE**: Tried nRF52840 code (from Anitti, Timur and my own), ESP32-S3 dual core code by Joe, my own custom ESP32 code on a resjacan, and many other iterations. All had message rates which were too low and variable. 35-50 Hz max achieved.

2. **ELM327**: (canbus via an OBDLink MX dongle) doesn't have developer support for high rates / dataloss due to protocol handling. I also found starting sessions hit or miss and frequent dropouts.

3. **Wifi**: plenty fast for ELM327 or RC2 / RC3, but I've had issues with it dropping mid session. I don't think Racechrono tries to reconnect to wifi unlike bluetooth.

Overall, the bluetooth implementation in Racechono seems to be the most tolerant to disconnects (will attempt to reconnect) and is trivial to initially pair and connect for sessions.