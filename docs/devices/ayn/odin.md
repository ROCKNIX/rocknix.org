---
search:
  exclude: true
---

# Ayn Odin

![](../../_inc/images/devices/ayn-odin.png){ .off-glb }

!!! info "M0 units with the touch controller at I2C address 0x20 do not have working touch yet. USB host and HDMI are not supported."

## Overview

| Device | CPU / Architecture | Kernel | GL driver | Vulkan driver | Interface |
| -- | -- | -- | -- | -- | -- |
| Ayn Odin (M0 / M2) | Qualcomm SD845 (SDM845) | Mainline Linux | Freedreno | Turnip | KWin + Emulation Station |

## Features

| Feature&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Notes |
| -- | -- |
| :material-wifi: Wifi | Can be turned on in Emulation Station under Main Menu > Network Settings |
| :simple-bluetooth: Bluetooth | Supports bluetooth audio and controllers |
| :material-fan: Fan | Can be set globally, per system or per game. |
| :material-lightbulb-on: LED | Supports selecting from a set of colors, battery level status, or turning the LED off. |

## Controls

{%set btn_north = 'X(NORTH)' %}
{%set btn_west = 'Y(WEST)' %}
{%set btn_south = 'B(SOUTH)' %}
{%set btn_east = 'A(EAST)' %}
{%set btn_hotkey_a = 'HOME' %}

{%include 'controls/extra.md' %}
{%include 'controls/retroarch.md' %}
{%include 'controls/aethersx2.md' %}
{%include 'controls/azahar.md' %}
{%include 'controls/bigpemu.md' %}
{%include 'controls/dolphin.md' %}
{%include 'controls/dolphinqt.md' %}
{%include 'controls/duckstation.md' %}
{%include 'controls/mupen64plus.md' %}
{%include 'controls/ppsspp.md' %}
{%include 'controls/xemu.md' %}

## Installation

### Step 1: Image SD card

First download the `SDM845` version of ROCKNIX from the [Latest Nightly Build](https://github.com/ROCKNIX/distribution-nightly/releases/latest) and follow the instructions listed on the [Install](../../../play/install/) page.

### Step 2: Install OpenABL

{%set abl_soc = 'SDM845' %}
{%include 'openabl/install.md' %}

### Step 3: Configure OpenABL

{%set abl_device = "'AYN Odin M0' / 'AYN Odin M2' as appropriate" %}
{%include 'openabl/configure.md' %}

## Additional References

- [Platform Documentation (SDM845)](https://github.com/ROCKNIX/distribution/tree/next/documentation/PER_DEVICE_DOCUMENTATION/SDM845)
