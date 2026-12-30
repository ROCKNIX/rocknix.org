---
search:
  exclude: true
---

# Retroid Pocket 6

![](../../_inc/images/devices/retroid-pocket-6.png){ .off-glb }

## Overview

| Device           | CPU / Architecture      | Kernel         | GL driver | Vulkan driver | Interface                |
| -----------------| ----------------------- | -------------- | --------- | ------------- | ------------------------ |
| Retroid Pocket 6 | Qualcomm 8gen2 (SM8550) | Mainline Linux | Freedreno | Turnip        | Sway + Emulation Station |

## Features

| Feature&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Notes                                                                                                   |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| :material-progress-check: Internal installation | See: [installtointernal](../../../play/installtointernal) |
| :material-wifi: Wifi                                                                                    | Can be turned on in Emulation Station under Main Menu > Network Settings                                |
| :simple-bluetooth: Bluetooth                                                                            | Supports bluetooth audio and controllers                                                                |
| :material-fan: Fan                                                                                      | Managed by the kernel.                                                                                  |
| :material-lightbulb-on: Joystick LEDS                                                                   | Supports selecting from a set of colors, battery level status, <br> or turning the joystick LEDS off.   |
| :material-sleep: Suspend | See: [Fake Suspend](../../../configure/fake-suspend) |

## Installation

### Step 1: Image SD card

First download the `SM8550` version of ROCKNIX and follow the instructions listed on the [Install](../../../play/install/) page.

### Step 2: Install OpenABL

{%set abl_scripts = 'run_script_as_root' %}
{%set abl_soc = 'SM8550' %}
{%include 'openabl/install.md' %}

### Step 3: Configure OpenABL

{%set abl_device = "'Retroid Pocket 6' / 'Retroid Pocket 6 TOP-DPAD' as appropriate" %}
{%include 'openabl/configure.md' %}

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

## Additional References

- [Platform Documentation (SM8550)](https://github.com/ROCKNIX/distribution/tree/next/documentation/PER_DEVICE_DOCUMENTATION/SM8550)
