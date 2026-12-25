# XXtra Spicy E22P / I2C firmware

## Current build: 2.8.4.24904d0 Beta (2026-12-25)

Official Meshtastic **v2.8.4.24904d0** with the E22P/I2C hardware settings.

| USB application | Bluetooth application | Source/build bundle |
|---|---|---|
| [UF2](firmware-spicy_e22p_i2c-2.8.4.24904d0.uf2) | [OTA ZIP](firmware-spicy_e22p_i2c-2.8.4.24904d0-ota.zip) | [Bundle](Spicy-E22P-I2C-2.8.4.24904d0.zip) |

See [build details, credits and installation](docs/E22P-2.8.4.md) and
[verification/checksums](verification/2.8.4.24904d0-standard.json).
This is for **E22P/I2C**, not the E22-900M33S 2 W module. No device was flashed.
A previously reported BLE verification timeout remains unverified on hardware.

Use GitHub's Download raw file button. Keep the OTA ZIP intact; the source/build bundle is not an OTA image.

This is a port of the published E22P recipe, [ascendr/firmware cb718ee5](https://github.com/ascendr/firmware/commit/cb718ee5ff294739232a5efefd4b53c8f6720af8), in an isolated variant, `spicy_e22p_i2c`. No tracked upstream source files were modified.

## Hardware configuration

| Setting | Value |
|---|---|
| PlatformIO environment | `spicy_e22p_i2c` |
| Board | `xiao_ble_sense`, nRF52840 |
| Meshtastic hardware model | 88, XIAO_NRF52_KIT |
| Radio | SX1262 |
| CS / DIO1 / BUSY / RESET | D4 / D1 / D3 / D2 |
| SPI SCK / MISO / MOSI | D8 / D9 / D10 |
| E22P module enable | D5, OUTPUT and HIGH in `initVariant()` |
| MCU RXEN | undefined in variant, defaults to RadioLib NC |
| MCU TXEN | RadioLib NC |
| TX RF switching | radio DIO2, unchanged from published E22P recipe |
| TCXO | radio DIO3, 1.8 V |
| SX1262 chip power maximum | 22 dBm |
| PA gain compensation | `TX_GAIN_LORA = 8` dB, as published by the author |
| I2C SDA / SCL | D6 / D7 (P1.11 / P1.12) |
| Button | D0 |
| GPS TX / RX | 30 / 31 (NFC pins P0.09 / P0.10); GPS remains enabled |

The PA gain is the author's configured value, not a measurement of this user's module. Upstream power handling, including region limits and its licensed-mode behavior, is unchanged. The build does not force a new radio-power setting or erase configuration.

## Reproduction

See [build details](docs/E22P-2.8.4.md#reproduce) for the exact commands and tool versions. The variant is generated from the upstream Seeed kit variant by [tools/prepare_e22p.py](tools/prepare_e22p.py).

## Flashing

Use this firmware on the XXtra Spicy nRF52840 E22P hardware with the wiring above. Save a configuration backup first if desired. Double-tap reset to enter its UF2 bootloader, then copy the supplied `.uf2` to the bootloader drive. Wait for the copy to finish and the device to restart. Reconnect and check that version `2.8.4.24904d0` is reported. Do not use an erase or factory-reset image for this update. An ordinary UF2 application update is intended to retain configuration, although preservation has not been tested on the user's hardware.

## Build another version with GitHub Actions

1. Open [Actions → Build E22P I2C firmware](https://github.com/KF7R/spicy-meshtastic-firmware/actions/workflows/build-e22p.yml).
2. Choose **Run workflow** and enter an official `meshtastic/firmware` release tag or full commit SHA. The default is `v2.8.4.24904d0`.
3. After a successful run, download the `spicy-e22p-i2c-<run number>` artifact. It includes the UF2, ELF/HEX, generated variant source and verification report. Artifacts expire after 90 days.
4. Review upstream radio/power changes and test the device before relying on a new version. Automatic UF2 checks establish file structure and target, not RF performance.

The workflow is manual only. It does not flash hardware, publish releases, or overwrite the published firmware. A changed upstream layout stops preparation for review. The published build was made locally with the same scripts, not by this workflow.

See [CHANGELOG.md](CHANGELOG.md) for changes and [CREDITS.md](CREDITS.md) for developer attribution, licensing and corresponding-source instructions. Portable source is in [variants/nrf52840/spicy_e22p_i2c](variants/nrf52840/spicy_e22p_i2c).

## Android Bluetooth OTA package

Download [firmware-spicy_e22p_i2c-2.8.4.24904d0-ota.zip](firmware-spicy_e22p_i2c-2.8.4.24904d0-ota.zip) using GitHub's **Download raw file** control. Keep this ZIP intact when selecting it as local firmware in an Android updater. The larger Spicy-E22P-I2C build bundle and GitHub artifact wrapper ZIPs are not DFU packages; extract an artifact wrapper once to obtain the inner `-ota.zip`.

The package was generated from the 2.8.4.24904d0 build using PlatformIO's bundled Adafruit nRF utility, with the upstream XIAO board settings. It contains an application BIN, DFU init DAT and manifest.json; no bootloader or SoftDevice image. Its 739,176-byte firmware payload matches the UF2 byte for byte. SHA256: `1b28d30073775099f5f045ebadbdeae2aed96416231e3e0b00948005a6a9f696`.

Android support depends on the installed app's local-file/legacy Nordic DFU support and the XIAO's installed bootloader and SoftDevice. These have not been identified or tested on this user's device. See [official Android update documentation](https://github.com/meshtastic/Meshtastic-Android/blob/main/docs/en/user/firmware.md). If local firmware is offered, connect by Bluetooth, open Settings → Advanced → Firmware Update and select this custom package. Do not select generic official Seeed firmware in place of the custom E22P build. If the updater rejects the package, stop and use USB UF2 recovery or investigate compatibility; do not replace the bootloader just to force the update.

Back up configuration, keep the phone close and both devices powered throughout transfer, and have USB recovery available. No factory erase is needed. On-device OTA installation, radio performance and configuration preservation remain untested.

Future manual builds include the OTA package in the main artifact and an `e22p-android-ota-<run number>` artifact. The collector checks manifest/application structure, ZIP integrity and agreement with the UF2 payload, and records an OTA checksum. No hardware control settings changed. See CREDITS.md for developer and dependency attribution.

### Android app compatibility

The Meshtastic Android app source ([tag checked](https://github.com/meshtastic/Meshtastic-Android/tree/v2.8.3)) includes LegacyDfuProtocol and application ZIP parsing. Its [FirmwareFileHandler](https://github.com/meshtastic/Meshtastic-Android/blob/v2.8.3/feature/firmware/src/commonMain/kotlin/org/meshtastic/feature/firmware/FirmwareFileHandler.kt) requires a matching connected-device target and the `-ota.zip` suffix. The published filename matches `spicy_e22p_i2c`. A node advertising a different environment or a generic Seeed target may reject the filename. Check the installed target before updating; do not rename arbitrary firmware to bypass a target check. Protocol support in source is not a completed on-device compatibility test.
