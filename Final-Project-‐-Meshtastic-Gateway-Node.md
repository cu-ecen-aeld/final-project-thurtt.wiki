
## Overview

For this project I have decided to create a Linux-based gateway node that connects to and acts as a member of the meshtastic mesh network. I've been wanting to experiment and help contribute to the construction of this network for a long time, and this project would serve as a first step to a deeper understanding of how the network functions. The end goal is to have a custom built, functioning gateway node with a repeatable recipe that others can use to build their own, or to use as a starting point for their own project.

### Basic Design

The gateway node will consist of three major functional components:
* A LoRA radio that will communicate on the meshtastic network using the 900Mhz unlicensed spectrum available in the US.
* A GPS module that will provide location information and a precise timing source for the software
* A single board computer with GPIO that will integrate all of the hardware and run the software that controls the hardware components
* An OLED display that will provide live status and connection information from the other components.

### Hardware Components

The hardware components used for this project consist of the following:
* Raspberry Pi 4 single board computer
* MAX-M8Q-0 GNSS/GPS Hat for Raspberry Pi
* SX1262 LoRA Hat module for Raspberry Pi
* SSD1351 OLED module w/ SPI interface
* PoE Splitter

### Software Requirements
* meshtasticd -- https://meshtastic.org/docs/meshtasticd/
* chronyc -- Enables GPS based clock synchronization
* mesh_status -- A custom daemon that queries the status of the mesh network and updates the oled display

### System Architecture

```mermaid
flowchart TB
    PoEInjector["PoE Injector"] --> RaspberryPi["Raspberry Pi 4"]
    RaspberryPi -- SPI --> SX1262["SX1262 HAT<br>LoRa Radio"] 
    RaspberryPi -- SPI --> OLED["SSD1351 OLED Display"]
    RaspberryPi -- UART --> GNSSHat["GNSS HAT<br>GPS Module"]
    SX1262 -- LoRa --> MeshNetwork["Meshtastic LoRa<br>Mesh Network"]

     PoEInjector:::power
     RaspberryPi:::sbc
     SX1262:::lora
     OLED:::display
     GNSSHat:::gnss
     MeshNetwork:::network
    classDef sbc stroke:#9FAAAB,fill:#ccdbdc
    classDef lora stroke:#64A0A7,fill:#80ced7
    classDef gnss stroke:#64A0A7,fill:#80ced7
    classDef display stroke:#64A0A7,fill:#80ced7
    classDef power stroke:#6E546A,fill:#8e6c88
    classDef network stroke:#6E546A,fill:#8e6c88
    
    style RaspberryPi color:#000000
    style SX1262 color:#000000
    style GNSSHat color:#000000
    style OLED color:#000000

```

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

## Target Build System

TBD: Mention whether you plan to use buildroot or Yocto.

## Hardware Platform

TBD: Mention hardware platform you plan to use. Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).

TBD: Mention the number and type of boards you would like to borrow from the department for your project or if you plan to source the hardware yourself.

## Open Source Projects Used

TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

## Previously Discussed Content

TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

## New Content

TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

## Shared Material

TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

## Source Code Organization

TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

## Group Overview

TBD: Fill in this section for group projects, delete it for individual projects
Team project members:

TBD: list members. List high level role in the project for each member

## Schedule Page

TBD: Include link to shared schedule wiki page below.
