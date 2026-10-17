# Project Overview

## Description

This project develops an Embedded Linux access-control demonstrator around a custom Linux kernel driver for the MFRC522 RFID reader. The MFRC522 communicates with the host processor over SPI. The custom kernel driver will initialize and communicate with the reader, retrieve card-detection information, and expose RFID events to userspace through a character-device interface. A userspace access-control service will consume these events, determine whether a detected card is authorized, and record the resulting decisions. The complete system will be integrated into a custom Yocto-built Linux image and deployed to a BeagleBone Black.

Development will be divided into three sprints. QEMU will be used to test the userspace application, service behavior, and embedded Linux image before the physical hardware integration phase. The actual SPI driver and target-specific Device Tree configuration will subsequently be validated on the BeagleBone Black with the MFRC522 connected.

The primary objective is to demonstrate practical Embedded Linux engineering across kernel-space development, userspace interfaces, Device Tree configuration, Yocto integration, and physical hardware bring-up.


## Specifications
* **Target Build System:** Yocto Project
* **Hardware Platform:** BeagleBone Black
* **External Peripherals:** MFRC522 RFID reader module
* **Hardware Interface:** SPI wired protocol

Reference Open Source Projects
[TBD]

Previously Discussed Content
* QEMU
* Character Device Driver
* Linux POSIX Application Programming
* 

New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

Team project members:
TBD: list members. List high level role in the project for each member

Schedule Page
TBD: Include link to shared schedule wiki page below.

Pages 4
Find a page or section…
[Home](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki)
[Dan's Final Project Video](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Dan's-Final-Project-Video)
[Final Project Assignment Schedule Page Tempate](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Final-Project-Assignment-Schedule-Page-Tempate)
[Project Overview](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview)
[Overview](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#overview)
[Target Build System](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#target-build-system)
[Hardware Platform](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#hardware-platform)
[Open Source Projects Used](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#open-source-projects-used)
[Previously Discussed Content](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#previously-discussed-content)
[New Content](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#new-content)
[Shared Material](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#shared-material)
[Source Code Organization](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#source-code-organization)
[Group Overview](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#group-overview)
[Team project members:](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#team-project-members)
[Schedule Page](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#schedule-page)
Clone this wiki locally
https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes.wiki.git
Footer
©
