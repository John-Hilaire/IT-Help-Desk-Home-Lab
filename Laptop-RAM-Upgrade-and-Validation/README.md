
# Laptop RAM Upgrade and Hardware Validation Lab

## Overview

This lab demonstrates the process of researching, performing, and validating a physical hardware upgrade on an Acer Nitro 5 laptop. The system was upgraded from 32 GB to 64 GB of RAM to improve multitasking and support multiple virtual machines in my IT home lab.

## Objectives

- Identify existing system hardware and memory specifications.
- Research RAM compatibility and capacity limitations.
- Follow electrostatic discharge (ESD) precautions.
- Safely remove and replace laptop memory modules.
- Verify hardware recognition and operating speed.

## System Specifications

| Component | Specification |
|---|---|
| Laptop | Acer Nitro 5 AN515-58 |
| Operating System | Windows 11 |
| Processor | Intel Core i5-12500H |
| Graphics Card | NVIDIA GeForce RTX 3060 Laptop GPU |
| Original Memory | 32 GB DDR4 (2 x 16 GB) |
| Upgraded Memory | 64 GB DDR4 (2 x 32 GB) |
| Memory Speed | 3200 MT/s |
| Form Factor | SO-DIMM |
| New Memory Brand | PNY |
| CAS Latency | CL22 |

## Tools Used

- Windows PowerShell
- Windows Task Manager
- Precision screwdriver
- Electronics duster
- PNY 64 GB DDR4 memory kit

## Implementation

### 1. Hardware Identification

Used PowerShell to identify the laptop model, processor, existing memory capacity, memory type, and operating speed.

### 2. Compatibility Research

Researched manufacturer specifications and confirmed that the Intel Core i5-12500H processor supports up to 64 GB of RAM.

Although Acer documented a maximum capacity of 32 GB, additional research indicated that a 64 GB configuration might be compatible.

### 3. Laptop Disassembly

- Shut down the laptop.
- Disconnected external power.
- Removed the bottom cover.
- Disconnected and removed the internal battery.
- Followed ESD precautions.
- Removed the memory shielding cover.

### 4. Memory Replacement

- Removed both original 16 GB DDR4 memory modules.
- Installed two new 32 GB PNY DDR4-3200 modules.
- Verified that both modules were properly seated.
- Reinstalled the memory shield, battery, and bottom cover.

### 5. Hardware Validation

Successfully booted into Windows 11 and verified the upgraded memory using Task Manager.

## Results

| Measurement | Before | After |
|---|---|---|
| Total Memory | 32 GB | 64 GB |
| Memory Modules | 2 x 16 GB | 2 x 32 GB |
| Memory Speed | 3200 MT/s | 3200 MT/s |
| Capacity Increase | Baseline | 100% |
| System Boot | Successful | Successful |

Windows successfully recognized all 64 GB of installed memory at 3200 MT/s.

Extended memory stability testing is recommended to confirm long-term reliability.

## Screenshots

### Original Memory Configuration
![Original Memory](Screenshots/01-Original-32GB-Memory-Configuration.webp)

### Laptop Disassembly
![Laptop Disassembly](Screenshots/02-Laptop-Disassembly.webp)

### Old and New RAM Comparison
![RAM Comparison](Screenshots/03-Old-and-New-RAM-Comparison.webp)

### New RAM Installation
![RAM Installation](Screenshots/04-New-64GB-RAM-Installation.webp)

### Installed Memory Inspection
![Memory Inspection](Screenshots/05-Installed-Memory-Inspection.webp)

### Successful Memory Verification
![64GB Verification](Screenshots/06-Successful-64GB-Memory-Verification.webp)

## Skills Demonstrated

- Computer hardware identification
- Hardware compatibility research
- Laptop disassembly and reassembly
- ESD safety procedures
- RAM installation
- PowerShell system administration
- Hardware validation and troubleshooting
- Technical documentation

## Conclusion

Successfully doubled the laptop's memory capacity from 32 GB to 64 GB. This upgrade provides additional resources for my VirtualBox environment, Active Directory labs, Windows Server, Windows deployment, and cybersecurity training.

This project demonstrates practical hardware maintenance and troubleshooting skills relevant to IT support, desktop support, and CompTIA A+ certification.

## Project Completion Date

December 31, 2026
