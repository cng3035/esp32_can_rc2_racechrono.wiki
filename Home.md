# Intro

The typical choice for motorcycle datalogging involves either a custom ecu, dashboard or external lap timer with ECU input.<br>

None of the choices above are appealing in my case:

* I'm not a frequent track rider, don't have a track only motorcycle and am extremely cost conscious.
  * A custom ECU and dashboard will not be available for my motorcycle, provide good value financially or be quick to implement
* Paying ~$1k for an AIM Solo 2 DL (with cable, mount, and taxes) provides me relative poor cost for hardware (value).
  * Only 10Hz GPS
  * Possibly 2000hz sum sampling rate.
* The datalogging system should be extensible with low cost commodity sensors.
  * The AIM vendor lock-in for software and hardware (smartycam, linear travel sensor, lack of non contact thermometer) is not appealing
* I would like to review data immediately at the track with minimal infrastructure
  * Don't want to be forced to lug a laptop around just to see a simple graph.

If you design your solution carefully, [Racechrono](https://racechrono.com/), can be a low cost, high data rate and multisensor alternative.

## Data Source

* The BMW S1000XR has a canbus network that is easy to access and has all the data we need.
* The canbus packets / PIDs that I care about fire at 100 Hz (or every 10 ms).

## Goals

* I would like to send specific canbus packet bytes as calculated channels to Racechrono
* I'd like to capture all the PIDs without rate limiting / missing packets.
  * There are 3 PIDs that are 100Hz
  * There is 1 PID that is 5Hz
  * This means that I need a 305Hz aggregate sampling rate



