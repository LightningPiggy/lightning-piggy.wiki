# General

## Sourcing Parts
Recommended links

LILYGO T5 V2.3.1 (2.13 inch screen) e-paper device: [AliExpress](https://www.lilygo.cc/lightningpiggy)

LILYGO TTGO T5 2.66 inch e-paper device: [AliExpress](https://www.aliexpress.com/item/1005002474854718.html?_t=pvid%3A9bb29399-3ea1-4b8e-abac-00d048f60d88&afTraceInfo=1005002474854718__pc__pcBridgePPC__xxxxxx__1689254152&spm=a2g0o.ppclist.product.mainProduct&ref=lightningpiggy.com)

## Creating an LNbits Wallet
We recommend using this [server instance](https://legend.lnbits.com/?ref=lightningpiggy.com) for testing and small amounts.
Please note this software is in BETA and you will need to bookmark/save the webpage for future access to your funds.

## Flashing the Firmware
Use our custom built [web installer](https://lightningpiggy.github.io/) to configure and flash the firmware to the device.

# LILYGO TTGO T5 2.66 inch E-paper device
The device does not turn on (device leds stay dark) when connected to my computer.
1. Check you have a USB to TTL (T-U2T) connector connected between the device and your USB cable.
2. Check the device is not faulty by connecting it to a power supply, instead of the computer. The red power led should light up.

# Building From Source

## MacOS iCloud and Arduino library conflicts 

Arduino library folder Conflicts: It has been noted in Arduino version 1.8.16 that conflicts can occur due to the iCloud upload status of files in the Arduino library folder that can prevent successful builds. One solution is wait until all folders and files have synchronised with iCloud before building.