---
search:
  exclude: true
---

# AYANEO Pocket MICRO 2

<!-- ![](../../_inc/images/devices/ayaneo-pocket-micro2.png){ .off-glb } -->
Image to come ...

## Overview

| Device | CPU / Architecture | Kernel | GL driver | Vulkan driver | Interface |
| -- | -- | -- | -- | -- | -- |
| AYANEO Pocket MICRO 2 | Qualcomm SD865 (SM8250) | Mainline Linux | Freedreno | Turnip | KWin + Emulation Station |

## Features

| Feature&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Notes |
| -- | -- |
| :material-progress-check: Internal installation | See: [installtointernal](../../../play/installtointernal) |
| :material-wifi: Wifi | Can be turned on in Emulation Station under Main Menu > Network Settings |
| :simple-bluetooth: Bluetooth | Supports bluetooth audio and controllers |
| :material-fan: Fan | Can be set globally, per system or per game. |
| :material-lightbulb-on: Joystick LEDS | Supports selecting from a set of colors, battery level status, or turning the joystick LEDS off. Both sticks always share one color, set with the RIGHT sliders. |
| :material-vibrate: Rumble | Can be turned on or off in Emulation Station under <br> Controller & Bluetooth Settings > Enable Rumble |
| :material-monitor: Video output | Supports video and audio over USB-C, using a USB-C to HDMI adapter. |

## Controls

{%set btn_north = 'X(NORTH)' %}
{%set btn_west = 'Y(WEST)' %}
{%set btn_south = 'B(SOUTH)' %}
{%set btn_east = 'A(EAST)' %}
{%set btn_hotkey_a = 'HOME' %}

{%include 'controls/extra.md' %}
{%include 'controls/retroarch.md' %}
{%include 'controls/mupen64plus.md' %}
{%include 'controls/ppsspp.md' %}
{%include 'controls/dolphinqt.md' %}
{%include 'controls/dolphin.md' %}
{%include 'controls/aethersx2.md' %}
{%include 'controls/xemu.md' %}
{%include 'controls/duckstation.md' %}
{%include 'controls/azahar.md' %}
{%include 'controls/gopher64.md' %}
{%include 'controls/bigpemu.md' %}

## Installation

!!! warning "Android and a locked bootloader"
    With the bootloader locked, Android stops booting once OpenABL is installed, because OpenABL doesn't have AYANEO's signing key. ROCKNIX still boots.
    If you want to keep using Android, unlock the bootloader first (Step 1). Unlocking erases Android's internal storage.
    If you only want ROCKNIX, you can skip the optional Step 1.

### Step 1 (optional): Unlock the bootloader

Do this before installing OpenABL, because the unlock command is AYANEO's own.

1. In Android, turn on Developer options, then turn on "OEM unlocking".
2. Reboot into fastboot mode and connect the device to a computer.
3. Run `fastboot getvar ufsno` and note the value.
4. Run `fastboot oem unlock <ufsno>sxyd`, with `sxyd` added directly to the end of the value from step 3.
5. Check with `fastboot getvar unlocked`.

`fastboot flashing unlock` doesn't work on this device.

### Step 2: Image SD card

First download the `SM8250` version of ROCKNIX from the [Latest Nightly Build](https://github.com/ROCKNIX/distribution-nightly/releases/latest) and follow the instructions listed on the [Install](../../../play/install/) page.

### Step 3: Install OpenABL

Use OpenABL 1.3 or newer.

{%include 'openabl/install.md' %}

!!! tip
    Copy `abl_a.img` and `abl_b.img` from the backup to another device. They're saved to Android's internal storage, which you can't reach if Android stops booting, and which unlocking erases.

### Step 4: Configure OpenABL

{%set abl_device = "'AYANEO Pocket MICRO 2'" %}
{%include 'openabl/configure.md' %}

## Additional References

- [Platform Documentation (SM8250)](https://github.com/ROCKNIX/distribution/tree/next/documentation/PER_DEVICE_DOCUMENTATION/SM8250)
