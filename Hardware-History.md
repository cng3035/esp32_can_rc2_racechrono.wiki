# Version 1 - ELM327, RC3
Acceptable start. Was mounted on the tail and wobbled a ton.<br>
No redundancy for gps data

## Mega 2560 - RC RC2 Bluetooth Serial Bridge
* RC3 sentences
  * BNO080 IMU - Attempt for Lean Angle
  * U-blox NEO-M8N - 18 Hz 

## Uno - Dedicated Canbus Logger
* MCP2515 
  * Logs all packets to SD card 

## OBDLink MX
* Used to Send canbus packets to RC via BT ELM327



# Version 2 - ELM327, RC3

## Mega 2560 - GPS M9N + IR 
* RC3 sentences
  * IR non contact thermometer for rear tire temperature
  * U-blox NEO-M9N - 25 Hz 

## Mega 2560 - RC RC2 Bluetooth Serial Bridge
* RC3 sentences
  * BNO080 IMU - Depreciated, reading from lean angle sensor on bike
  * U-blox NEO-M8N - 18 Hz 

## Uno - Unchanged

## OBDLink MX
* Used to Send canbus packets to RC via BT ELM327

Dual transmitter sources for gps redundancy

# Version 2.5 - ELM327, RC3, RRT BLE

## Mega 2560 - GPS M9N + IR - Unchanged

## Mega 2560 - GPS M8N
* RC3 sentences
  * BNO080 IMU - Depreciated, reading from lean angle sensor on bike
  * U-blox NEO-M8N - 18 Hz 

## Uno - Unchanged
## OBDLink MX  - Unchanged

## ResjaRubberTrack
* IR Temperature and suspension for rear wheel

Changlog:
* Added ResjaRubberTrack
* Reading from lean angle sensor on bike

# Version 3

## Mega 2560 - GPS M9N + IR
* RC3 sentences
  * IR non contact thermometer for rear tire temperature - removed due to sensor hardware failure

## Mega 2560 - GPS M8N  - Unchanged
## Uno - Unchanged
## OBDLink MX  - Unchanged
## ResjaRubberTrack  - Unchanged

Added ResjaRubberTrack

So, after all that experimentation, I stuck with using an ublox NEO-M9N @ 25 Hz and an Arduino DUE that was acting like a canbus aggregator / bridge to an OBDLink LX. The DUE would hardware filter for the PIDs I was interested in on CAN0 (bike side), then combine the interesting bytes into a single fake "master" PID on CAN1 so the OBDLink could just look for that single PID and spit them out as fast as possible. It worked ok, nearly 75 Hz, but there was still dataloss when the OBDLink would get stopped by racechrono and also many packets would make their way to racechrono but not get parsed. The reason I stuck with it was the OBDLink would enable videos to render with the correct channel name label and gauge types in Racechrono (and not with analog channels on a DIY device).


# V5

But now, with the release of the v8.0 beta, you can now assign arbitrary analog channels to various visualizations. I went back to my code base to hack together "native" esp32 BT RFCOMM Serial RC2 proof of concept and it seems to working well and sending data at nearly 100hz. Not track tested yet but it has worked well on the canbus emulator on the test bench and also on the bike. An Esp32 (either a resjacan or T-CAN485) is plugged into the bike's canbus and uses interrupts for the 4 PIDs I care about. It parses, calculates and stores channel values and fires off a RC2 message each time a 100Hz PID is parsed.
