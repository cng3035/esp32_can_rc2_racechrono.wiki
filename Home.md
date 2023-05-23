# Intro

The typical choice for motorcycle datalogging involves either a custom ecu, dashboard or external lap timer with ECU input.<br>
I think that paying ~$1k for an AIM Solo 2 DL (with cable, mount, and taxes) is excessive

## Data Source

* The BMW S1000XR has a canbus network.
* The PIDs that I care about fire at 100 Hz (or every 10 ms).

## Goals

* I would like to send select channels to Racechrono
* I'd like to capture all the PIDs without rate limiting / missing packets.
* I would like to review data immediately at the track with minimal infrastructure
  * The system should be extensible with low cost commodity sensors



