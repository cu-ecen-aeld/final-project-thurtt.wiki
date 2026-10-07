
## Overview

For this project, I have decided to create a Linux-based gateway node that connects to and acts as a member of the Meshtastic mesh network. I've been wanting to experiment and help contribute to the construction of this network for a long time, and this project would serve as a first step to a deeper understanding of how the network functions. The end goal is to have a custom-built, functioning gateway node with a repeatable recipe that others can use to build their own, or to use as a starting point for their own project.

### Basic Design

The gateway node will consist of four major functional components:
* A LoRA radio that will communicate on the Meshtastic network using the 900MHz unlicensed spectrum available in the US
* A GPS module that will provide location information and a precise timing source for the software
* A single board computer with GPIO that will integrate all of the hardware and run the software that controls the hardware components
* An OLED display that will provide live status and connection information from the other components

### Hardware Components

The hardware components used for this project consist of the following:
* Raspberry Pi 4 single board computer
* MAX-M8Q-0 GNSS/GPS Hat for Raspberry Pi
* ~~SX1262 LoRA Hat module for Raspberry Pi~~
* RFM95W LoRA Hat module for Raspberry Pi. The module above will not work with meshtasticd.
* SSD1351 OLED module w/ SPI interface
* PoE Splitter

### Software Requirements
* **meshtasticd:** Primary service controlling the mesh network
* **chrony:** Enables GPS based clock synchronization
* **mesh_statusd:** A daemon that queries the status of the mesh network and updates the OLED display

### System Architecture

#### Hardware Architecture

The hardware design mainly consists of off-the-shelf modules that easily connect to the Raspberry Pi. This makes the entire system easy to assemble and will allow more focus on integrating the software of the various system components. The LoRA radio module is a Raspberry Pi HAT that physically attaches to the GPIO pins of the Raspberry Pi 4 board. It uses SPI to communicate with the Pi board and provides all connectivity to the mesh network. 

The GNSS/GPS module is also a HAT that can attach to the Pi Board, but it can also be wired in as a standalone module if there is a compatibility issue between the two HATs. The GPS module communicates using UART over a USB connection, so there are lots of options for integration with the system. The final main component is the OLED display. This display will also use SPI, and there's a C library with a number of included fonts which should make integration straightforward. The entire system is powered by power over ethernet to allow for flexible placement. This gateway node will eventually also serve as a route to the internet, but that is beyond the scope of this project. The diagram below illustrates the hardware components of the system and how they're connected.

```mermaid
flowchart TB
    PoEInjector["PoE Injector"] --> RaspberryPi["Raspberry Pi 4"]
    RaspberryPi -- SPI --> SX1262["SX1262 HAT<br>LoRa Radio"] 
    RaspberryPi -- SPI --> OLED["SSD1351 OLED Display"]
    RaspberryPi -- UART --> GNSSHat["GNSS HAT<br>GPS Module"]
    RaspberryPi -- TTL --> Console["Serial Console"]
    SX1262 -- LoRa --> MeshNetwork["Meshtastic LoRa<br>Mesh Network"]

     PoEInjector:::power
     RaspberryPi:::sbc
     SX1262:::lora
     OLED:::display
     GNSSHat:::gnss
     MeshNetwork:::network
     Console:::console
    classDef sbc stroke:#9FAAAB,fill:#ccdbdc
    classDef lora stroke:#64A0A7,fill:#80ced7
    classDef gnss stroke:#64A0A7,fill:#80ced7
    classDef display stroke:#64A0A7,fill:#80ced7
    classDef power stroke:#6E546A,fill:#8e6c88
    classDef network stroke:#6E546A,fill:#8e6c88
    classDef console stroke:#6E546A,fill:#8e6c88
    
    style RaspberryPi color:#000000
    style SX1262 color:#000000
    style GNSSHat color:#000000
    style OLED color:#000000

```

#### Software Architecture

The software used on and built for this system will be used to integrate all of the hardware components and provide system and network status to provide information on how the node is operating on the mesh network. The software will be packaged as an installable OS image, and all of the components will be included on that image. The Raspberry Pi will use a TTL to USB serial console to allow for system administration without a display or connection to the network. It won't be necessary to build or configure any software once the image is installed. Most of the meshstastic functionality will be provided by the `meshtasticd` service. This service will interface with the LoRA radio and manage all connections to the network. It will also interface with the GPS module to provide location information. 

System timing will be precisely controlled using the `chronyc` service which will use the GPS module to sync the system clock to microsecond accuracy. This is necessary to ensure the proper timing behavior of any of the wireless protocols being used.
 
Most of the custom software will be built around the OLED display. The `mesh_statusd` will be a bespoke service that collects information about the state of the mesh network and the overall system, and renders it on the OLED display so that someone can quickly get information about the system without having to connect using more invasive means like SSH or serial. This service will run as a normal daemon, and run upon system startup.

The diagram below illustrates how all of the software components of the system will interact with each other.

```mermaid
flowchart LR
    subgraph Software["Raspberry Pi 4 Software"]
        Meshtasticd["meshtasticd<br/>Meshtastic Service"]:::sbc
        Chronyc["chronyc<br/>Time Synchronization"]:::sbc
        MeshStatusd["mesh_statusd<br/>Status Service"]:::power
        Linux["Linux System<br/>Metrics and State"]:::power
    end

    subgraph Hardware["Gateway Hardware"]
        GPS["GNSS HAT<br/>GPS Module"]:::gnss
        LoRa["SX1262 HAT<br/>LoRa Radio"]:::lora
        OLED["SSD1351 OLED Display"]:::display
    end



    GPS -->|GPS data| Meshtasticd
    LoRa -->|LoRa radio interface| Meshtasticd
    GPS -->|Time reference| Chronyc
    Meshtasticd -->|Mesh and node data| MeshStatusd
    Linux -->|System status data| MeshStatusd
    MeshStatusd -->|Status information| OLED

    classDef sbc stroke:#9FAAAB,fill:#ccdbdc,color:#1c2d37
    classDef lora stroke:#64A0A7,fill:#80ced7,color:#1c2d37
    classDef gnss stroke:#64A0A7,fill:#80ced7,color:#1c2d37
    classDef display stroke:#64A0A7,fill:#80ced7,color:#1c2d37
    classDef power stroke:#6E546A,fill:#8e6c88,color:#ffffff
```

#### Testing and Validation

The testing and validation will occur at three different layers:
* mesh_statusd will have unit tests that will run automatically to validate the code
* The linux system will be checked after image installation to ensure all services are running and in good health
* The functionality of the entire system will be tested manually using another Meshtastic device to verify wireless connectivity. The time sync will be tested against a known accurate clock

## Target Build System

The target build system will use Yocto to create the Linux image. The expected artifacts are images for both the Raspberry Pi and for QEMU.

## Hardware Platform

The hardware platform will be a Raspberry Pi 4B single board computer. It has the performance, reliability and ease of integration that makes it a great fit for this project

## Open Source Projects Used

Beyond Yocto and open source packages that are bundled with Yocto, I'll be using the following open source projects:
* meshtasticd - Meshtastic service (GPLv3 License) https://github.com/meshtastic/meshtastic
* meshtasticd Yocto - A bitbake recipe for meshtasticd (GPLv3 License) https://github.com/buildroot-meshtastic/meta-meshtastic
* chronyc - Chrony timesync client (GPLv2 License) https://gitlab.com/chrony/chrony
* ~~GeckoOS SSD1351 library - A C library for the SSD1351 chip used in the OLED display (MIT License) https://github.com/Gecko05/SSD1351-Driver-Library~~
* Waveshare OLED examples - OLED example code for the RGB OLED display. This library has a permissive license and was more complete than the GeckoOS library https://files.waveshare.com/upload/2/2c/OLED_Module_Code.7z

## Previously Discussed Content

I plan to use a number of the Yocto build utilities that were used for the assignments in ECEA-5306. At this point, I don't believe I'll need to use any other content from previous classes and/or lectures.

I used the daemon code from ECEA-5306: https://github.com/cu-ecen-aeld/assignments-3-and-later-thurtt/tree/main/server

## New Content

Most of the new content that I will be covering will be centered around integrating wireless radios and GPS communication technologies into a customized embedded Linux platform

## Shared Material

No shared material from previous courses has been identified that will be used in this project

## Source Code Organization


The Yocto Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-thurtt

mesh_statusd code will be hosted in in a repository at https://github.com/thurtt/mesh_statusd

## Group Overview

N/A

## Blockers

~~Currently blocked on integrating meshtasticd with the radio hardware. I ordered a new hat, and will have to work on other components while waiting for it to arrive. This will result in re-arranging sprint goals. See Issue https://github.com/thurtt/mesh_statusd/issues/15~~ (Resolved)


## Schedule Page

https://github.com/users/thurtt/projects/2

## Student Video Demos

https://github.com/cu-ecen-aeld/final-project-thurtt/wiki/Thomas-Hurtt's-Final-Project-Video

## Future Work

* Add more metrics to the OLED status display
* Resolve a few minor bugs:
  * Sometimes the connection to the meshtastic API times out. I'm not sure why that is, but it may require an upgrade to the latest version
  * The radio configuration one-shot service doesn't appear to set all of the radio configuration parameters on the first boot
* Review security and close up some security holes before putting the gateway into service
* Create a guide so people interested in the meshtastic network can use it to build their own gateway
