# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Image Processing Lab
The Image Processing lab interfaces with the following:

* User LEDs and push buttons of the TI MSP432 LaunchPad
* Adafruit 1.8" Color TFT LCD Display with microSD Card Breakout - ST7735R - [Product Link](https://www.adafruit.com/product/358)

The `img` folder contains the source images (`cat.jpg` and `pikachu.png`). They were converted to the
`cat` and `pikachu` arrays in the CCS project using `tools/image_to_st7735.py`.

## Overview
Utilizing SPI communications drive an LCD screen. Button presses will handle which image is outputted and if the edge detection is applied.

## Components Used
    - MSP432 LaunchPad
    - USB-A to Micro-USB Cable
    - 1.8" Color TFT LCD Display (ST7735R)

## Analysis and Results
Images cycled correctly, filter was applied.

## Known Issues or Limitations

## References