# Intro

The typical choice for canbus datalogging involves either a custom ecu, dashboard or external lap timer with ECU input<br>
I think that paying ~$1k for an AIM Solo 2 DL (with cable, mount, and taxes) is excessive

I would like to review data immediately at the track with minimal infrastructure and be able to extend the system with low cost commodity sensors

# Goals

* The BMW S1000XR has a canbus network.
  * I would like to send select values to Racechrono
* The PIDs that I care about fire at 100 Hz (or every 10 ms).
  * I'd like to capture all the PIDs without rate limiting / missing packets.
