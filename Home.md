# Intro

The typical choice for motorcycle datalogging involves either a custom ecu, dashboard or external lap timer with ECU input.<br>

Here are some reasons why none of the above choices works in my case:

* I'm not a frequent track rider, don't have a track only motorcycle and am extremely cost conscious.
* I think that paying ~$1k for an AIM Solo 2 DL (with cable, mount, and taxes) is excessive.
* The datalogging system should be extensible with low cost commodity sensors.
* I would like to review data immediately at the track with minimal infrastructure

Luckily if you design your solution carefully, [Racechrono](https://racechrono.com/), can be a low cost, high data rate and multisensor solution.

## Data Source

* The BMW S1000XR has a canbus network.
* The PIDs that I care about fire at 100 Hz (or every 10 ms).

## Goals

* I would like to send select canbus packet bytes as calculated channels to Racechrono
* I'd like to capture all the PIDs without rate limiting / missing packets.
*
  * The system should be extensible with low cost commodity sensors



