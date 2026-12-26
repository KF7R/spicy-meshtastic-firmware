# XXtra Spicy E22P / I2C firmware

Custom Meshtastic firmware for the XXtra Spicy nRF52840 board with an **E22P** radio and I2C on D6/D7. Not for the E22-900M33S 2 W module.

## Download

**2.8.4.24904d0 Beta** (2026-12-25), built from [official Meshtastic v2.8.4.24904d0](https://github.com/meshtastic/firmware/releases/tag/v2.8.4.24904d0)

| Install over | File |
|---|---|
| USB | [UF2](firmware-spicy_e22p_i2c-2.8.4.24904d0.uf2) |
| Bluetooth | [OTA ZIP](firmware-spicy_e22p_i2c-2.8.4.24904d0-ota.zip) (keep it zipped) |
| Source and build files | [Bundle](Spicy-E22P-I2C-2.8.4.24904d0.zip) (not for installing) |

Use GitHub's **Download raw file** button. Checksums are in the [verification record](verification/2.8.4.24904d0-standard.json).

> This build passed compile and file checks but has not been tested on hardware. Try it on a node you can reach by USB first.

## Before you update

- Back up your configuration and keys.
- New US nodes default to LongTurbo when the region is first picked on the device screen. LongTurbo and LongFast nodes cannot hear each other. Existing presets are kept.
- Upgrading from 2.7 gives the node a new node number and turns off public position and telemetry broadcasts.

## Install over USB

1. Double-tap reset to enter the UF2 bootloader.
2. Copy the `.uf2` file to the drive that appears and wait for the restart.
3. Check that the node reports `2.8.4.24904d0`.

Do not use a factory-erase image for a normal update.

## Install over Bluetooth (Android)

1. Connect in the Meshtastic app and open Settings → Advanced → Firmware Update.
2. Choose the local file option and select the `-ota.zip`.
3. Keep the phone close and both devices powered until the node restarts.

The node must already report the target `spicy_e22p_i2c`; otherwise install over USB. Do not rename files to get past a target check, and do not pick the official Seeed firmware, which lacks these settings. Keep USB access available: a previously reported Bluetooth verification timeout has not been confirmed fixed.

## Hardware settings

| Setting | Value |
|---|---|
| Board | `xiao_ble_sense`, nRF52840 |
| Reported hardware model | 88, XIAO_NRF52_KIT |
| Radio | SX1262 |
| CS / DIO1 / BUSY / RESET | D4 / D1 / D3 / D2 |
| SPI SCK / MISO / MOSI | D8 / D9 / D10 |
| E22P module enable | D5, held high |
| TX RF switching | radio DIO2 |
| TCXO | radio DIO3, 1.8 V |
| Chip power maximum | 22 dBm |
| PA gain allowance | 8 dB |
| I2C SDA / SCL | D6 / D7 |
| Button | D0 |
| GPS TX / RX | 30 / 31 (NFC pins) |

The 8 dB gain comes from the published recipe, not a measurement of your module.

## Build it yourself

Run the [Build E22P I2C firmware](https://github.com/KF7R/spicy-meshtastic-firmware/actions/workflows/build-e22p.yml) workflow with an official Meshtastic tag, or follow the [build details](docs/E22P-2.8.4.md).

## Credits and license

Hardware recipe by [ascendr](https://github.com/ascendr/firmware/commit/cb718ee5ff294739232a5efefd4b53c8f6720af8); firmware by the Meshtastic contributors. See [CREDITS.md](CREDITS.md), [CHANGELOG.md](CHANGELOG.md) and [LICENSE](LICENSE) (GPL-3.0).
