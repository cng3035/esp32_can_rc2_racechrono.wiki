# Overarching Goals
The BMW S1000XR has a canbus network. I would like to send that data to Racechrono

The PIDs that I care about fire at 100 Hz (or every 10 ms). I'd like to capture all the data at that rate.

## Hardware History
### Version 1 - ELM327, RC3

Mega 2560 - RC RC2 Bluetooth Serial Bridge
* RC3 sentences
  * BNO080 IMU - Attempt for Lean Angle
  * U-blox NEO-M8N - 18 Hz 

Uno - Dedicated Canbus Logger
* MCP2515 
  * Logs all packets to SD card 

OBDLink MX
* Used to Send canbus packets to RC via BT ELM327

Acceptable start. Was mounted on the tail and wobbled a ton.
No redundancy for gps data

### Version 2 - ELM327, RC3

Mega 2560 - GPS M9N + IR 
* RC3 sentences
  * IR non contact thermometer for rear tire temperature
  * U-blox NEO-M9N - 25 Hz 

Mega 2560 - RC RC2 Bluetooth Serial Bridge
* RC3 sentences
  * BNO080 IMU - Depreciated, reading from lean angle sensor on bike
  * U-blox NEO-M8N - 18 Hz 

Uno - Unchanged

OBDLink MX
* Used to Send canbus packets to RC via BT ELM327

Dual transmitter sources for gps redundancy

### Version 2.5 - ELM327, RC3, RRT BLE

Mega 2560 - GPS M9N + IR - Unchanged

Mega 2560 - GPS M8N
* RC3 sentences
  * BNO080 IMU - Depreciated, reading from lean angle sensor on bike
  * U-blox NEO-M8N - 18 Hz 

Uno - Unchanged
OBDLink MX  - Unchanged

ResjaRubberTrack
* IR Temperature and suspension for rear wheel

Changlog:
* Added ResjaRubberTrack
* Reading from lean angle sensor on bike

### Version 3


Mega 2560 - GPS M9N + IR
* RC3 sentences
  * IR non contact thermometer for rear tire temperature - removed due to sensor hardware failure

Mega 2560 - GPS M8N  - Unchanged
Uno - Unchanged
OBDLink MX  - Unchanged
ResjaRubberTrack  - Unchanged

Added ResjaRubberTrack

So, after all that experimentation, I stuck with using an ublox NEO-M9N @ 25 Hz and an Arduino DUE that was acting like a canbus aggregator / bridge to an OBDLink LX. The DUE would hardware filter for the PIDs I was interested in on CAN0 (bike side), then combine the interesting bytes into a single fake "master" PID on CAN1 so the OBDLink could just look for that single PID and spit them out as fast as possible. It worked ok, nearly 75 Hz, but there was still dataloss when the OBDLink would get stopped by racechrono and also many packets would make their way to racechrono but not get parsed. The reason I stuck with it was the OBDLink would enable videos to render with the correct channel name label and gauge types in Racechrono (and not with analog channels on a DIY device).


### V5

But now, with the release of the v8.0 beta, you can now assign arbitrary analog channels to various visualizations. I went back to my code base to hack together "native" esp32 BT RFCOMM Serial RC2 proof of concept and it seems to working well and sending data at nearly 100hz. Not track tested yet but it has worked well on the canbus emulator on the test bench and also on the bike. An Esp32 (either a resjacan or T-CAN485) is plugged into the bike's canbus and uses interrupts for the 4 PIDs I care about. It parses, calculates and stores channel values and fires off a RC2 message each time a 100Hz PID is parsed.

Some closing items:

I second Anitti's mention of the Monitor API. Magnus has a quick demo of it on his youtube (www.youtube.com/watch?v=f61Pw1ZjPyw). I've also made 2 modules that I'm testing with: 1. A bluetooth audio module that will verbally tell me if I'm slower or faster during the lap via the helmet comm so I don't have to look at the phone (both time and speed). 2. A strip of 8 neopixels that tell me if my speed is higher or lower than my reference lap.

Check out https://github.com/MagnusThome/RejsaRubberTrac for suspension / IR tire temperature logging if you haven't seen the project yet. Since its BLE (and thus slow), i'm thinking about folding some of the suspension travel stuff into the high rate BT RFCOMM link as an analog channel. However there is no incentive right now other than datalogging as the visualization won't reflect the additional data.

I'm guessing that you already have some PIDs and their equations for the S1000RR. If you don't, here is the fork of the big S1000 spreadsheet with some of my observations, racechrono specific items and notes:

https://docs.google.com/spreadsheets/d/1Tn1NUKs-iS0VNayEWnzZ38CHXNaqZsz723aXRCn4e_U/edit?usp=sharing

I've also yet to test a racechono DIY device on a wired ethernet network. Something like:

Bike ---Canbus---> Raspberry Pi / esp32 ---USB OTG Ethernet---> Phone (Racechrono as TCP DIY device).

Should be the fastest / most reliable. It looks like you already have a pi / code and care about high rate data unlike most =). Let me know if you head near that direction, I would be interested in the results.


## All the things that didn't work for me:
1. **BLE**: Tried nRF52840 code (from Anitti, Timur and my own), ESP32-S3 dual core code by Joe, my own custom ESP32 code on a resjacan, and many other iterations. All had message rates which were too low and variable. 35-50 Hz max achieved.

2. **ELM327**: (canbus via an OBDLink MX dongle) doesn't have developer support for high rates / dataloss due to protocol handling. I also found starting sessions hit or miss and frequent dropouts.

3. **Wifi**: plenty fast for ELM327 or RC2 / RC3, but I've had issues with it dropping mid session. I don't think Racechrono tries to reconnect to wifi unlike bluetooth.

Overall, the bluetooth implementation in Racechono seems to be the most tolerant to disconnects (will attempt to reconnect) and is trivial to initially pair and connect for sessions.

[Racechrono Spreadsheet](https://docs.google.com/spreadsheets/d/1Tn1NUKs-iS0VNayEWnzZ38CHXNaqZsz723aXRCn4e_U/edit?usp=sharing)

# Useful Reading / Sources:
* [https://racechrono.com/forum/discussion/1911/datalogging-on-bmw-s1000rr-r-2013-2018](https://racechrono.com/forum/discussion/1911/datalogging-on-bmw-s1000rr-r-2013-2018)
* [https://github.com/aollin/racechrono-ble-diy-device](https://github.com/aollin/racechrono-ble-diy-device)
* [https://www.seanfoley.blog/bmw-s1000r-motorcycle-canbus-hacking](https://www.seanfoley.blog/bmw-s1000r-motorcycle-canbus-hacking)