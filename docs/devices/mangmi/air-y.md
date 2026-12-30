---
search:
  exclude: true
---

# Mangmi Air Y

![](../../_inc/images/devices/mangmi-air-y.png){ .off-glb }

## Overview

| Device | CPU / Architecture | Kernel | GL driver | Vulkan driver | Interface |
| -- | -- | -- | -- | -- | -- |
| Mangmi Air Y | Qualcomm SD662 (SM6115) | Mainline Linux | Freedreno | Turnip | KWin + Emulation Station |

## Features

| Feature&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Notes |
| -- | -- |
| :material-progress-check: Internal installation | See: [installtointernal](../../../play/installtointernal) |
| :material-wifi: Wifi | Can be turned on in Emulation Station under Main Menu > Network Settings |
| :simple-bluetooth: Bluetooth | Supports bluetooth audio and controllers |
| :material-lightbulb-on: Joystick LEDS | Supports selecting from a set of colors, battery level status, <br> or turning the joystick LEDS off. |
| :material-vibrate: Rumble | Can be turned on or off in Emulation Station under <br> Controller & Bluetooth Settings > Enable Rumble |
| :material-sleep: Suspend | Supports suspend. |

## Controls

{%set btn_north = 'X(NORTH)' %}
{%set btn_west = 'Y(WEST)' %}
{%set btn_south = 'B(SOUTH)' %}
{%set btn_east = 'A(EAST)' %}
{%set btn_hotkey_a = 'HOME' %}

{%include 'controls/extra.md' %}
{%include 'controls/aethersx2.md' %}
{%include 'controls/azahar.md' %}
{%include 'controls/dolphin.md' %}
{%include 'controls/duckstation.md' %}
{%include 'controls/hypseus-singe.md' %}
{%include 'controls/melonds.md' %}
{%include 'controls/mupen64plus.md' %}
{%include 'controls/openbor.md' %}
{%include 'controls/ppsspp.md' %}
{%include 'controls/retroarch.md' %}
{%include 'controls/vice.md' %}
{%include 'controls/yabasanshiro.md' %}

## Installation

### Step 1: Image SD card

First download the `SM6115` version of ROCKNIX from the [Latest Nightly Build](https://github.com/ROCKNIX/distribution-nightly/releases/latest) and follow the instructions listed on the [Install](../../../play/install/) page.

### Step 2: Install OpenABL

{%set abl_soc = 'SM6115' %}
{%include 'openabl/install.md' %}

### Step 3: Configure OpenABL

{%set abl_device = "'MANGMI Air Y'" %}
{%include 'openabl/configure.md' %}

## Additional References

- [Platform Documentation (SM6115)](https://github.com/ROCKNIX/distribution/tree/next/documentation/PER_DEVICE_DOCUMENTATION/SM6115)
