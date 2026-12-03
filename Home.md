# Project Overview

## Description

This project develops an Embedded Linux access-control demonstrator around a custom Linux kernel driver for the MFRC522 RFID reader. The MFRC522 communicates with the host processor over SPI. The custom kernel driver will initialize and communicate with the reader, retrieve card-detection information, and expose RFID events to userspace through a character-device interface. A userspace access-control service will consume these events, determine whether a detected card is authorized, and record the resulting decisions. The complete system will be integrated into a custom Yocto-built Linux image and deployed to a BeagleBone Black.

Development will be divided into three sprints. QEMU will be used to test the userspace application, service behavior, and embedded Linux image before the physical hardware integration phase. The actual SPI driver and target-specific Device Tree configuration will subsequently be validated on the BeagleBone Black with the MFRC522 connected.

The primary objective is to demonstrate practical Embedded Linux engineering across kernel-space development, userspace interfaces, Device Tree configuration, Yocto integration, and physical hardware bring-up.

## Architecture
![architecture](https://github.com/JayanthBalan/aeld-final-project-JayanthBalan/blob/main/documentation/Schematic.png)

## Problem Statement
Embedded Linux systems frequently interact with external peripherals through hardware buses such as SPI, I²C, and UART. A working peripheral integration requires more than writing an application that processes sensor data: the operating system must correctly identify and configure the device, communicate with its hardware interface, handle errors, and provide a usable interface to applications.

This project addresses that problem through an RFID-based access-control demonstrator.

Rather than relying entirely on an existing userspace RFID library, the project will implement a custom Linux kernel driver for the MFRC522. The driver will manage the hardware-facing operations and expose card events through a defined kernel/userspace interface. A separate userspace service will implement the access-control policy.

The project will also demonstrate how a custom peripheral driver and its supporting application can be packaged into a reproducible embedded Linux image using Yocto.

## Specifications
* **Target Build System:** Yocto Project
* **Hardware Platform:** BeagleBone Black
* **External Peripherals:** MFRC522 RFID reader module
* **Hardware Interface:** SPI wired protocol

## Reference Open Source Projects
- [Arduino_MFRC522v2](https://github.com/OSSLibraries/Arduino_MFRC522v2)

## Previously Discussed Content
* QEMU
* Character Device Driver
* Linux POSIX Application Programming
* Kernel Modules
* Yocto

## New Content
* MFRC522 RFID Reader Driver
* Device Tree
* Hardware Integration
* SPI protocol

## Shared Material
None

## Source Code Organization
- Yocto Repository will be hosted at [Custom-Linux-Kernel-Driver-for-SPI-Based-RFID-Integration](https://github.com/JayanthBalan/Custom-Linux-Kernel-Driver-for-SPI-Based-RFID-Integration.git).
- Application code will be hosted in a repository at [Custom-Linux-Kernel-Driver-for-SPI-Based-RFID-Integration](https://github.com/JayanthBalan/Custom-Linux-Kernel-Driver-for-SPI-Based-RFID-Integration.git).

## Team project members
**JayanthBalan** (Solo Project)

## Project Schedule
[Schedule Page](https://github.com/users/JayanthBalan/projects/1)

## Project Demo
[Video](https://youtu.be/Wg1m6tbT4cI?si=wiq4FJZyD4BwCjYQ)
