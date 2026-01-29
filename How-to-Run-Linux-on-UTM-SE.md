# How to Run Linux on UTM SE

## Caution!
* Virtual machines consume a significant amount of RAM and storage space on your device.
* This guide explains how to run virtual machines on iPads and iPhones, rather than MacBooks.
* Any damage to your device is the user's responsibility.

## Basic Setup
* Please ensure you have at least 40GB of storage space.
* Installing ISO files requires a significant amount of RAM.
* At least 5GB of RAM is recommended.

# Virtual Machine Guide

## 1. Installing UTM SE
1. Go to the App Store on your iPhone.
2. Search for UTM SE.
3. Install UTM SE.

## 2. Downloading the ISO File
1. Download a lightweight Linux ISO image.
* Recommended: Debian, Ubuntu, Alpine Linux
2. Go to UTM SE and click the + button to create a new virtual machine. 3. Select Linux for the operating system and skip the hardware settings.
4. Click the "Browse..." button to locate the ISO file and insert the ISO file you just downloaded.
6. Complete the remaining architecture settings and other settings, then click the "Finish" button.

## 3. Opening the Virtual Machine
1. Open the virtual machine. The virtual machine will consume RAM and storage space, so the device will become hot. Cool it with a fan or similar device. If the device is small, use two pencils as support to keep it off the ground.

2. Once the ISO file is copied to the device, it will reboot. You will need to remove the ISO file from the CD. If you leave the ISO file in place, the installation will restart from the beginning.

# Exceptions

##1. Display is not active: This is the most common error when running a Linux virtual machine. Check that the architecture matches the ISO file and that the system architecture matches the architecture.
* This may be due to a CPU issue. Try setting your CPU to qemu64 or qemu32 and running it.
* If you're using an older version of Linux, you'll need to uncheck UEFI boot.

## 2. Boot order error: This error can be easily resolved.
1. In Settings, check if the ISO file is above the storage drive.

2. If the storage drive is above the ISO file, drag and drop the ISO file drive to the top.

## 3. Blank ISO file: Sometimes, some people download files from the UTM SE Gallery. Most of the files downloaded from the UTM SE Gallery are basic setup files, and the ISO file is often blank. In this case, place the Linux ISO separately in the empty ISO drive.