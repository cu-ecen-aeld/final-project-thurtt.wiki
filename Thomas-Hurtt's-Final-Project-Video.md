# Overview

This page is an overview of the Meshtastic Gateway project for ECEA-5307

## Video Outline

See: [Meshtastic Final Project Demo Video](https://drive.google.com/file/d/1RZzsqz-fH1Z5Z7m9keThzyzymNKU4SmF/view?usp=sharing)

The video demonstrates:
  * A short overview of the hardware components
  * PoE and Raspberry Pi connection
  * GPS Module
  * Status OLED
  * UART terminal interface
  * Connecting a device
  * Sending a message to the device

## Challenges

I encountered a number of challenges when building this project, but there were three major issues that really took a lot of effort to overcome.

1. Building the the meshtasticd daemon took many days of trial and error and lots of experimenting with compiler and linker flags. Meshtasticd uses Portduino, which is an arduino translation layer, and it required lots of modifications to compiler and linker flags. The platformio dependency was especially troublesome, and I had to create a small python script to patch the linker flags in its own build to support the yocto build environment.

1. The Waveshare SX1262 LoRA Hat module for Raspberry Pi turned out to be incompatible with meshtastic since it primarily used a UART interface, even though my initial research showed that it used SPI. I'm not sure where I went wrong in my initial effort to spec out the device, but I had to scramble to find a backup LoRa radio module. I ended up settling on the Adafruit RFM95W LoRA Hat, which ended up working well.

1. The OLED module should have been pretty straightforward, but I spent many days trying to get it to work. Finally, after a light night session with the oscilloscope on the gpio pins, I discovered that the pins that I was using for RST and DC were floating at 800mV instead of being pulled high. Switching to different GPIO pins sovled the problem immediately.

## Lessons Learned

The most important things that I learned building this project were:

1. Really read an understand the datasheet when specifying hardware. One minor oversight can create a costly problem later on.

1. I learned a lot about the workings of Yocto, especially around how to set up recipes for a layer, how to used layers to make the build process modular. Yocto is definitely a challenging build platform, but it's very powerful, and just about every imaginable parameter is confgurable.

1. I learned a lot about how to troubleshoot issues with the SPI device interconnect. I've used SPI devices before, but have never had to  diagnose a problem at the signal level before.