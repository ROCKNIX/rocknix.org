# :material-chip: OpenABL

[OpenABL](https://github.com/OpenHandheldCollective/OpenABL) is the bootloader that starts ROCKNIX on Qualcomm devices. It replaces the ABL (Android bootloader) in internal storage, and can still boot Android.

!!! note "Qualcomm devices only"
    Only the devices listed below use OpenABL. Devices with Rockchip, Allwinner, Amlogic or other chips don't need it.

## Which ABL does my device use?

OpenABL has one image per chip. Never flash an image made for a different chip.

| Device | Chip | OpenABL image |
| -- | -- | -- |
| [Ayn Odin](../devices/ayn/odin.md) | SDM845 | `abl_signed-SDM845.elf` |
| [Anbernic RG 55G1](../devices/anbernic/rg55g1.md) | SM4450 | `abl_signed-SM4450.elf` |
| [Retroid Pocket Classic](../devices/retroid/retroid-pocket-classic.md) | SM4450 | `abl_signed-SM4450.elf` |
| [Mangmi Air X](../devices/mangmi/air-x.md) | SM6115 | `abl_signed-SM6115.elf` |
| [Mangmi Air Y](../devices/mangmi/air-y.md) | SM6115 | `abl_signed-SM6115.elf` |
| [Retroid Pocket Duo Lite](../devices/retroid/retroid-pocket-duo-lite.md) | SM6115 | `abl_signed-SM6115.elf` |
| [TrimUI Brick Hammer Pro U](../devices/trimui/brick-hammer-pro-u.md) | SM6450 | `abl_signed-SM6450.elf` |
| [Anbernic RG DDS](../devices/anbernic/rg-dds.md) | SM7675 | `abl_signed-SM7675.elf` |
| [Ayn Thor Lite](../devices/ayn/thor-lite.md) | SM8250 | `abl_signed-SM8250.elf` |
| [Mangmi Air Y Pro](../devices/mangmi/air-y-pro.md) | SM8250 | `abl_signed-SM8250.elf` |
| [Mangmi Pocket Max](../devices/mangmi/pocket-max.md) | SM8250 | `abl_signed-SM8250.elf` |
| [Retroid Pocket 5](../devices/retroid/retroid-pocket-5.md) | SM8250 | `abl_signed-SM8250.elf` |
| [Retroid Pocket Flip2](../devices/retroid/retroid-pocket-flip2.md) | SM8250 | `abl_signed-SM8250.elf` |
| [Retroid Pocket Mini](../devices/retroid/retroid-pocket-mini.md) | SM8250 | `abl_signed-SM8250.elf` |
| [AYANEO Pocket ACE](../devices/ayaneo/pocket-ace.md) | SM8550 | `abl_signed-SM8550.elf` |
| [AYANEO Pocket DMG](../devices/ayaneo/pocket-dmg.md) | SM8550 | `abl_signed-SM8550.elf` |
| [AYANEO Pocket DS](../devices/ayaneo/pocket-ds.md) | SM8550 | `abl_signed-SM8550.elf` |
| [AYANEO Pocket EVO](../devices/ayaneo/pocket-evo.md) | SM8550 | `abl_signed-SM8550.elf` |
| [AYANEO Pocket S](../devices/ayaneo/pocket-s.md) | SM8550 | `abl_signed-SM8550.elf` |
| [AYANEO Pocket S Mini](../devices/ayaneo/pocket-s-mini.md) | SM8550 | `abl_signed-SM8550.elf` |
| [Ayn Odin 2](../devices/ayn/odin2.md) | SM8550 | `abl_signed-SM8550.elf` |
| [Ayn Odin 2 Mini](../devices/ayn/odin2mini.md) | SM8550 | `abl_signed-SM8550.elf` |
| [Ayn Odin 2 Portal](../devices/ayn/odin2portal.md) | SM8550 | `abl_signed-SM8550.elf` |
| [Ayn Thor](../devices/ayn/thor-sm8550.md) | SM8550 | `abl_signed-SM8550.elf` |
| [Retroid Pocket 6](../devices/retroid/retroid-pocket-6.md) | SM8550 | `abl_signed-SM8550.elf` |
| [Retroid Pocket Nova](../devices/retroid/retroid-pocket-nova.md) | SM8550 | `abl_signed-SM8550.elf` |
| [AYANEO Pocket S2](../devices/ayaneo/pocket-s2.md) | SM8650 | `abl_signed-SM8650.elf` |
| [KONKR Pocket FIT](../devices/konkr/pocket-fit.md) | SM8650 | `abl_signed-SM8650.elf` |
| [Ayn Odin 3](../devices/ayn/odin3.md) | SM8750 | `abl_signed-SM8750.elf` |
| [KONKR Pocket FIT Elite](../devices/konkr/pocket-fit-elite.md) | SM8750 | `abl_signed-SM8750.elf` |

The Retroid Pocket Duo Lite reports its chip as QCS6125. It uses the SM6115 image.

## Installing OpenABL

Follow the installation steps on your device's page, linked in the table above. There are two ways to install OpenABL, and both run in Android:

- **OpenABL Installer app**: picks and downloads the right image for your device, and backs up your current ABL first. See below.
- **Scripts on the ROCKNIX SD card**: the `openabl` folder has the right image for the ROCKNIX version you downloaded, and works without internet.

### OpenABL Installer app

The app needs Android 11 or later and an internet connection.

- In Android, download the APK from the [OpenABL Installer releases](https://github.com/OpenHandheldCollective/OpenABL-Android-Installer/releases/latest) page and install it.
- Open the app and check that the chip it shows matches the table above.
- Select 'Install OpenABL' and confirm. The app backs up both ABL slots, then writes OpenABL to them and checks each one.
- Copy the backup from `Download/OpenABL` in Internal Storage to your computer.

The app needs root, which it gets in one of these ways:

| Device | How the app gets root |
| -- | -- |
| AYANEO and KONKR | Built into the firmware |
| Retroid | Built into the firmware |
| Ayn, or any device rooted with Magisk or KernelSU | `su` |
| Anything else | The app saves `openabl-installer.sh` in the `Download` folder. Run it as root with your device's own tool. |

### Restoring your original ABL

Open the app and select 'Restore a backup'. It only accepts backups made on the same model.

## Using OpenABL

Hold Volume Down while powering on to open the menu. Volume Up and Volume Down move the selection, and Power selects.
