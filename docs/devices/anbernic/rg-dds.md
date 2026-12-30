---
search:
  exclude: true
---

# Anbernic RG DDS

![](../../_inc/images/devices/anbernic-rg-dds.png){ .off-glb }

## Overview

| Device | CPU / Architecture | Kernel | GL driver | Vulkan driver | Interface |
| -- | -- | -- | -- | -- | -- |
| Anbernic RG DDS | Qualcomm Snapdragon G2 Gen 2 (SM7675) | Mainline Linux | Freedreno | Turnip | KWin + Emulation Station |

## Features

| Feature&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Notes |
| -- | -- |
| :material-progress-check: Internal installation | See: [installtointernal](../../../play/installtointernal) |
| :material-monitor: Dual Screen | Both screens are touch enabled. Nintendo DS and 3DS default to dual screen layouts. <br> See: [Bottom Screen](#bottom-screen) for single screen games. |
| :material-wifi: Wifi | Can be turned on in Emulation Station under Main Menu > Network Settings |
| :simple-bluetooth: Bluetooth | Supports bluetooth audio and controllers |
| :material-fan: Fan | Can be set globally, per system or per game. |
| :material-lightbulb-on: LED | The power LED can be set to green, red or amber, set to battery level status, or turned off. <br> Battery level status: green above 20%, red at 20% or below, blinking red at 5% or below. <br> The lower LED lights amber while charging. |
| :material-vibrate: Rumble | Can be turned on or off in Emulation Station under <br> Controller & Bluetooth Settings > Enable Rumble |
| :material-sleep: Suspend | Supports deep suspend. |

## Bottom Screen

When playing single screen games, the bottom screen can show extra content. It is set in Emulation Station under System Settings > Hardware > Bottom Screen Content:

| Option | Description |
| -- | -- |
| Off | The bottom screen is not used for single screen games. |
| Virtual Console | RetroArch only. Provides quick saves and loads, RetroAchievements and more. |
| Control Center | Always on, but dims or disappears after a timeout; tap it to bring it back. Provides quick metrics and settings, plus a small set of useful apps that can be expanded with your own applications (see [Cornerstone](https://github.com/beebono/cornerstone#your-own-apps)). |
| V.CNSL + C.CNTR | Uses Virtual Console in RetroArch and Control Center everywhere else. |

## Controls

{%set btn_north = 'X(NORTH)' %}
{%set btn_west = 'Y(WEST)' %}
{%set btn_south = 'B(SOUTH)' %}
{%set btn_east = 'A(EAST)' %}
{%set btn_hotkey_a = 'Anbernic Logo' %}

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

First download the `SM7675` version of ROCKNIX from the [Latest Nightly Build](https://github.com/ROCKNIX/distribution-nightly/releases/latest) and follow the instructions listed on the [Install](../../../play/install/) page.

### Step 2: Install OpenABL

{%set abl_scripts = 'rg_settings' %}
{%set abl_soc = 'SM7675' %}
{%include 'openabl/install.md' %}

??? note "Alternative: flash OpenABL with fastboot"
    If you prefer, OpenABL can be flashed from a PC using fastboot instead of the RG Settings app.
    This method does not back up your current ABL.

    1. Download and extract the [SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools#downloads) on your PC.
    2. Copy `abl_signed-SM7675.elf` from the `openabl` folder on the SD card to the SDK Platform Tools folder.
    3. Enable Developer Mode and USB debugging in Android, then connect the device to your PC.
    4. Open a terminal in the SDK Platform Tools folder and reboot into fastbootd:
        ```
        adb reboot fastboot
        ```
    5. Flash OpenABL (the active ABL slot is detected automatically):
        ```
        fastboot flash abl abl_signed-SM7675.elf
        ```

### Step 3: Configure OpenABL

{%set abl_device = "'Anbernic RG DDS'" %}
{%include 'openabl/configure.md' %}

## Additional References

- [Platform Documentation (SM7675)](https://github.com/ROCKNIX/distribution/tree/next/documentation/PER_DEVICE_DOCUMENTATION/SM7675)
