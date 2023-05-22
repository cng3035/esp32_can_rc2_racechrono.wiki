# Overarching Goals
The BMW S1000XR has a canbus network. I would like to send that data to Racechrono

The PIDs that I care about fire at 100 Hz (or every 10 ms). I'd like to capture all the data at that rate.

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