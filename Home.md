[Racechrono Spreadsheet](https://docs.google.com/spreadsheets/d/1Tn1NUKs-iS0VNayEWnzZ38CHXNaqZsz723aXRCn4e_U/edit?usp=sharing)

## Bare Bones
* [M9N Ublox (M9N-5883)](https://www.amazon.com/gp/product/B08TB17BK7/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B08TB17BK7&linkCode=as2&tag=regressiontesting-20&linkId=c92bc444d8ec6e1d04ca994fad6fe632)
  * 25Hz GPS with compass
  * Alternative: [SAM-M8Q](https://amzn.to/3EI2jjI)
    * Inexpensive 18hz GPS
* [HC-05](https://amzn.to/3EIYF9r)
  * Used to transmit the GPS / RC2 / RC3 data to RaceChrono

## Light Build (Everything in Bare Bones Build plus)
* Arduino Mega / [Clone](https://amzn.to/3o2R6V4)
  * Super advantageous over an Uno due to the 3 hardware serials
    * The arduino is used as a serial bridge - usb for the arduino's serial, bluetooth, open log and gps
    * Since we have 3 hardware serials we can hook up 3 serial devices and still have dedicated communication with the arduino
  * The mega sends commands to our GPS over serial on boot for 18Hz and turns off non relevant messages
* [OpenLog](https://amzn.to/2ZergmE)
  * Lazy way to get full 115200 bps logging
    * Don't need to hack serial buffers or deal with interrupts, just stream it at full speed to serial
  * Blackbox to tolerate bluetooth / racechrono issues
    * Captures all NMEA sentences
    * Captures all RC2 / RC3 sentences
* Not needed if you trust racechrono or don't need NMEA sentences
  * Super useful for troubleshooting / rich data
* Build your own canbus cable
  * BMW Repair Cable - 83300413581
    * Allows the MXLink to connect to the bike's can bus
    * You can also request a [free sample from TE](https://www.te.com/usa-en/product-1-967658-1.html?te_bu=Cor&te_type=oth&te_campaign=oth_glo_cor-oth-global-oth-ecomm-fy20-smplorderconf-prodt_sma-1595_2&elqCampaignId=91272)
  * Female obd
    * I harvested mine from a cheap [OBD Splitter](https://amzn.to/3EIYF9r)
* [MXLink](https://amzn.to/3kwm1XG)
  * Canbus bluetooth dongle
  * Can also be used for motoscan
* [Racechrono](https://racechrono.com/)
  * Can produce videos with [overlaid telemetry](https://photos.app.goo.gl/3cYEWuUMuPmfwAG96)
  * Laptimer
  * Datalogger
    * GPS
    * Canbus
## Full (Everything in Light + Bare Bones Build plus)
* Arduino Uno / [Clone](https://amzn.to/3zzrTnx)
  * Used to run the MCP2515 shield with the default sample sketch
* [CAN-BUS Shield V2](https://amzn.to/3hYA9XU) 
  * Any [MCP2515](https://amzn.to/2XJsPJa) / CanBus chip for arduino will work
  * The DB9 serial port is not vibration resistant, solder directly to the board and pot the wires
* [OpenLog](https://amzn.to/2ZergmE)
  * Again we are lazy and want full 115200 bps logging

# Useful Reading / Sources:
* [https://racechrono.com/forum/discussion/1911/datalogging-on-bmw-s1000rr-r-2013-2018](https://racechrono.com/forum/discussion/1911/datalogging-on-bmw-s1000rr-r-2013-2018)
* [https://github.com/aollin/racechrono-ble-diy-device](https://github.com/aollin/racechrono-ble-diy-device)
* [https://www.seanfoley.blog/bmw-s1000r-motorcycle-canbus-hacking](https://www.seanfoley.blog/bmw-s1000r-motorcycle-canbus-hacking)