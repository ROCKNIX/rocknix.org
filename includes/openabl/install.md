{%- if not abl_scripts -%}
{%- set abl_scripts = 'root' -%}
{%- endif -%}
[OpenABL](https://github.com/OpenHandheldCollective/OpenABL) is the bootloader used to boot ROCKNIX on Qualcomm devices. This device uses the **{{ abl_soc }}** image, `abl_signed-{{ abl_soc }}.elf`. Never flash an image made for a different chip. See [OpenABL](../../../play/openabl) for the full device list.

Install it using **one** of the options below.

#### Option 1: OpenABL Installer app

The app needs Android 11 or later and an internet connection.

- In Android, download the APK from the [OpenABL Installer releases](https://github.com/OpenHandheldCollective/OpenABL-Android-Installer/releases/latest) page and install it.
- Open the app and check that it shows {{ abl_soc }} as the chip.
- Select 'Install OpenABL' and confirm. The app downloads the image, backs up your current ABL and then installs OpenABL.
- If the app can't get root, it saves `openabl-installer.sh` in the `Download` folder instead.
{%- if abl_scripts == 'run_script_as_root' %} Run it from Settings -> Handheld Settings -> Advanced -> Run Script as Root.
{%- elif abl_scripts == 'root_scripts' %} Import it in the 'Handheld Settings' app under 'Advanced' -> 'Root Scripts', then run it from 'Script Management'.
{%- elif abl_scripts == 'rg_settings' %} Enable Developer Mode, import it in the 'RG Settings' app with 'Import Root Scripts', then run it from 'Manage Root Scripts'.
{%- else %} Run that script as root.
{%- endif %}
- Copy the backup from `Download/OpenABL` in Internal Storage to your computer.

#### Option 2: Scripts on the SD card

- Once you have written the image to an SD card, insert the card and boot into Android.
- Copy the `openabl` folder from the SD card to the root of Android Internal Storage.
{%- if abl_scripts == 'run_script_as_root' %}
- Navigate to Settings -> Handheld Settings -> Advanced -> Run Script as Root.
- Select the `openabl` folder on the Internal Storage.
- Run the `backup_abl.sh` script to backup your current ABL.
- After backup, run the `flash_abl.sh` script to flash OpenABL.
{%- elif abl_scripts == 'root_scripts' %}
- Launch the 'Handheld Settings' app, navigate to 'Advanced' -> 'Root Scripts' and import the `backup_abl.sh` and `flash_abl.sh` scripts from the `openabl` folder on Internal Storage.
- Navigate to 'Script Management' and run the `backup_abl.sh` script to backup your current ABL.
- After backup, navigate to 'Script Management' and run the `flash_abl.sh` script to flash OpenABL.
{%- elif abl_scripts == 'rg_settings' %}
- Enable Developer Mode in Android.
- Launch the built-in 'RG Settings' app, tap 'Import Root Scripts' and import the `backup_abl.sh` and `flash_abl.sh` scripts from the `openabl` folder on Internal Storage.
- Tap 'Manage Root Scripts', then tap the play icon next to `backup_abl.sh` to backup your current ABL.
- After backup, tap the play icon next to `flash_abl.sh` to flash OpenABL.
{%- else %}
- Execute as root the `backup_abl.sh` script from the Internal Storage to backup your current ABL.
- After backup, execute as root the `flash_abl.sh` script to flash OpenABL.
{%- endif -%}
