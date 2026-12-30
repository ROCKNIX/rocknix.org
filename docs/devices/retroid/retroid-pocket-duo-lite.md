---
search:
  exclude: true
---

# Retroid Pocket Duo Lite

![](../../_inc/images/devices/retroid-pocket-duo-lite.png){ .off-glb }

!!! info "The Duo Lite uses an SM6125 chip but runs the `SM6115` build."

## Overview

| Device | CPU / Architecture | Kernel | GL driver | Vulkan driver | Interface |
| -- | -- | -- | -- | -- | -- |
| Retroid Pocket Duo Lite | Qualcomm SD665 (SM6115) | Mainline Linux | Freedreno | Turnip | KWin + Emulation Station |

## Features

| Feature&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Notes |
| -- | -- |
| :material-progress-check: Internal installation | See: [installtointernal](../../../play/installtointernal) |
| :material-monitor: Dual Screen | Both screens are supported and touch enabled. |
| :material-wifi: Wifi | Can be turned on in Emulation Station under Main Menu > Network Settings |
| :simple-bluetooth: Bluetooth | Supports bluetooth audio and controllers |
| :material-fan: Fan | Managed by the kernel. |
| :material-lightbulb-on: LED | Supports selecting from a set of colors, battery level status, or turning the LED off. |
| :material-vibrate: Rumble | Can be turned on or off in Emulation Station under <br> Controller & Bluetooth Settings > Enable Rumble |
| :material-sleep: Suspend | Supports suspend. Close the lid to sleep and open it to wake. |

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

{%set abl_scripts = 'run_script_as_root' %}
{%set abl_soc = 'SM6115' %}
{%include 'openabl/install.md' %}

### Step 3: Configure OpenABL

{%set abl_device = "'Retroid Pocket Duo Lite'" %}
{%include 'openabl/configure.md' %}

## Additional References

- [Platform Documentation (SM6115)](https://github.com/ROCKNIX/distribution/tree/next/documentation/PER_DEVICE_DOCUMENTATION/SM6115)
