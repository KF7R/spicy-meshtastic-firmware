# XXtra Spicy E22P / I2C firmware

## Current standard build: 2.8.4.24904d0 Beta (2026-12-25)

Official Meshtastic **v2.8.4.24904d0** with the original E22P/I2C hardware settings.
No additional MQTT hacks or experimental PR port. Older downloads remain below.

| USB application | Bluetooth application | Source/build bundle |
|---|---|---|
| [UF2](firmware-spicy_e22p_i2c-2.8.4.24904d0.uf2) | [OTA ZIP](firmware-spicy_e22p_i2c-2.8.4.24904d0-ota.zip) | [Bundle](Spicy-E22P-I2C-2.8.4.24904d0.zip) |

See [build details, credits and installation](docs/E22P-2.8.4.md) and
[verification/checksums](verification/2.8.4.24904d0-standard.json).
This is for **E22P/I2C**, not the E22-900M33S 2 W module. No device was flashed.
The previous BLE verification timeout remains unverified on hardware.

## 2.8.3 alpha build (2026-11-29, downloads removed)

The 2.8.3.65961e2 downloads were removed on 2026-12-25 because the binaries contained a local build-machine path. Use 2.8.4 instead. Records kept: [build details](docs/E22P-2.8.3.md) | [checksums](verification/2.8.3.65961e2-standard.json)

## Retained 2.8.2 alpha builds (2026-11-04)

The 2.8.1 downloads have since been removed. These builds use official **v2.8.2.d5f1619** (d5f16191ca28b01b5024f590f04a67f25d66f1b1), not the revoked 2.8.2 release.

- **Standard E22P/I2C:** [build and artifacts](https://github.com/KF7R/spicy-meshtastic-firmware/actions/runs/41800952073), environment spicy_e22p_i2c. Compilation and UF2/OTA validation passed.
- **Experimental duplicate MQTT uplinks:** [successful build and tests](https://github.com/KF7R/spicy-meshtastic-firmware/actions/runs/41802323525), separate environment spicy_e22p_i2c_pr10531. See [scope, credits, source and test plan](docs/PR10531-2.8.2.md). This is a conservative adaptation of PR10531, not an unmodified cherry-pick. It preserves normal dispatch and opaque-PKI handling and only adds accepted decoded duplicates.

No hardware is flashed by these workflows. MQTT analytics must be tested on a private broker with a working nRF52 client proxy/transport. The previous BLE verification timeout remains unresolved; do not infer mast-ready OTA recovery from a successful build. Alpha 2.8.2 also changes XEdDSA signing and licensed-mode verification behavior; review the [upstream release notes](https://github.com/meshtastic/firmware/releases/tag/v2.8.2.d5f1619).

### Versioned downloads

| Build | USB application | Bluetooth application | Source/build bundle |
|---|---|---|---|
| Standard alpha | [UF2](firmware-spicy_e22p_i2c-2.8.2.d5f1619.uf2) | [OTA ZIP](firmware-spicy_e22p_i2c-2.8.2.d5f1619-ota.zip) | [Bundle](Spicy-E22P-I2C-2.8.2.d5f1619.zip) |
| Experimental PR10531 | [UF2](firmware-spicy_e22p_i2c_pr10531-2.8.2.d5f1619.uf2) | [OTA ZIP](firmware-spicy_e22p_i2c_pr10531-2.8.2.d5f1619-ota.zip) | [Bundle](Spicy-E22P-I2C-2.8.2.d5f1619-PR10531-experimental.zip) |

Use GitHub's Download raw file button. Keep the OTA ZIP intact; the source/build bundle is not an OTA image. The experimental environment has a distinct target name and Android may reject it when the installed firmware advertises another target. Use the correct UF2 over USB for the initial experimental install rather than bypassing the target check by renaming. Hardware testing is still required. Versioned checksums are in [verification/](verification/).

## 2.8.1 build record (downloads removed)

The 2.8.1.8e6a88d downloads were removed on 2026-12-25 because they contained a local build-machine path. Use the current build above. The hardware settings and flashing steps below still apply.

This build ports the published E22P changes from [ascendr/firmware cb718ee5](https://github.com/ascendr/firmware/commit/cb718ee5ff294739232a5efefd4b53c8f6720af8) to [official Meshtastic v2.8.1.8e6a88d](https://github.com/meshtastic/firmware/releases/tag/v2.8.1.8e6a88d). GitHub's releases API identified this as the latest published alpha during this task on October 1, 2026 (America/Phoenix).

It uses a new isolated variant, `spicy_e22p_i2c`. No tracked upstream source files were modified. This is a port of the published E22P recipe, not an exact reconstruction of the separately distributed `spicy_2w_i2c-2.8.1.d4482a2` binary.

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

1. Check out official firmware commit `8e6a88d06f44cad26f1e8d7cd402939ccacb9b4c`.
2. Copy the supplied `spicy_e22p_i2c` directory to `variants/nrf52840/`.
3. Run `pio run -e spicy_e22p_i2c`.

The custom variant is a copy of the upstream kit variant, with the author's three E22P defines and D5 initialization applied, and the I2C environment selected. The configuration uses the upstream Nordic platform 11.0.0 and ARM GCC package `1.90301.200702`.

For the local Windows build, the framework was retrieved in shallow checkouts to avoid a slow full-history download. A local PlatformIO package override pointed to that checkout. Its commit is the exact upstream-pinned `0fd295f13203e93df19d578073646ec32f2bf45a`; its TinyUSB and nRFCrypto dependencies were checked out at `d6294767525fa16eaa4e29e118dcb6a7420a4da7` and `2be11062ac56cf75a9a8b8ed087ad495421403f4`. The supplied portable configuration uses upstream's normal package definition instead of the machine-specific override.

## Verification records

The build completed successfully. Flash usage is 692,652 / 815,104 bytes (85.0%); static RAM usage is 96,540 / 248,832 bytes (38.8%). Upstream's warm-region, interrupt-handler, and variant-linkage guards passed. The UF2 contains 2,706 blocks, starts at `0x27000`, and ends at `0xD0200` including block padding. Its embedded version and environment are `2.8.1.8e6a88d` and `spicy_e22p_i2c`. Linked disassembly at `0x9D1B2` through `0x9D1C6` confirms calls equivalent to `pinMode(5, 1)` and `digitalWrite(5, 1)`.

UF2 SHA256: `2660f2a7e093ff6dc94269fa1759b96a0ff59e40f26eefcb5e3069be3007ad6f`.

The build log, effective preprocessor definitions, UF2 validation result, and linked `initVariant()` disassembly accompany the delivered build. UF2 checks cover block magic, family, payload size, block counts, duplicate addresses, application address bounds, and embedded target/version strings. Build success and those checks do not establish on-device radio or sensor performance. No hardware was flashed or tested.

## Flashing

Use this firmware on the XXtra Spicy nRF52840 E22P hardware with the wiring above. Save a configuration backup first if desired. Double-tap reset to enter its UF2 bootloader, then copy the supplied `.uf2` to the bootloader drive. Wait for the copy to finish and the device to restart. Reconnect and check that the version you flashed is reported. Do not use an erase or factory-reset image for this update. An ordinary UF2 application update is intended to retain configuration, although preservation has not been tested on the user's hardware.

## Build another version with GitHub Actions

1. Open [Actions → Build E22P I2C firmware](https://github.com/KF7R/spicy-meshtastic-firmware/actions/workflows/build-e22p.yml).
2. Choose **Run workflow** and enter an official `meshtastic/firmware` release tag or full commit SHA. The default is `v2.8.4.24904d0`.
3. After a successful run, download the `spicy-e22p-i2c-<run number>` artifact. It includes the UF2, ELF/HEX, generated variant source and verification report. Artifacts expire after 90 days.
4. Review upstream radio/power changes and test the device before relying on a new version. Automatic UF2 checks establish file structure and target, not RF performance.

The workflow is manual only. It does not flash hardware, publish releases, or overwrite the original firmware. A changed upstream layout stops preparation for review. Hosted baseline build [run #1](https://github.com/KF7R/spicy-meshtastic-firmware/actions/runs/40077960007) passed end to end on October 24, 2026, including compilation, UF2/OTA payload checks and artifact upload.

See [CHANGELOG.md](CHANGELOG.md) for changes and [CREDITS.md](CREDITS.md) for developer attribution, licensing and corresponding-source instructions. Portable source is in [variants/nrf52840/spicy_e22p_i2c](variants/nrf52840/spicy_e22p_i2c).

## Android Bluetooth OTA package

Download [firmware-spicy_e22p_i2c-2.8.4.24904d0-ota.zip](firmware-spicy_e22p_i2c-2.8.4.24904d0-ota.zip) using GitHub's **Download raw file** control. Keep this ZIP intact when selecting it as local firmware in an Android updater. The larger Spicy-E22P-I2C build bundle and GitHub artifact wrapper ZIPs are not DFU packages; extract an artifact wrapper once to obtain the inner `-ota.zip`.

Record of the removed 2.8.1 OTA package: it was generated from the existing verified E22P HEX using PlatformIO's bundled Adafruit nRF utility, with the upstream XIAO board settings: device type 0x0052 and SoftDevice requirement 0x0123. It contains an application BIN, DFU init DAT and manifest.json (legacy Nordic DFU 0.5); no bootloader or SoftDevice image. Its 692,652-byte firmware payload was compared byte for byte with the original UF2. ZIP integrity passed. SHA256: `102ec46b173919428aa8be6386b3f8d0a084f912e7830029d97e6bb8cb1bf844`.

Android support depends on the installed app's local-file/legacy Nordic DFU support and the XIAO's installed bootloader and SoftDevice. These have not been identified or tested on this user's device. See [official Android update documentation](https://github.com/meshtastic/Meshtastic-Android/blob/main/docs/en/user/firmware.md). If local firmware is offered, connect by Bluetooth, open Settings → Advanced → Firmware Update and select this custom package. Do not select generic official Seeed firmware in place of the custom E22P build. If the updater rejects the package, stop and use USB UF2 recovery or investigate compatibility; do not replace the bootloader just to force the update.

Back up configuration, keep the phone close and both devices powered throughout transfer, and have USB recovery available. No factory erase is needed. On-device OTA installation, radio performance and configuration preservation remain untested.

Future manual builds include the OTA package in the main artifact and an `e22p-android-ota-<run number>` artifact. The collector checks manifest/application structure, ZIP integrity and agreement with the UF2 payload, and records an OTA checksum. No hardware control settings changed. See CREDITS.md for developer and dependency attribution.

### Android 2.8.3 check

The tagged [v2.8.3 source](https://github.com/meshtastic/Meshtastic-Android/tree/v2.8.3) includes LegacyDfuProtocol and application ZIP parsing. Its [FirmwareFileHandler](https://github.com/meshtastic/Meshtastic-Android/blob/v2.8.3/feature/firmware/src/commonMain/kotlin/org/meshtastic/feature/firmware/FirmwareFileHandler.kt) requires a matching connected-device target and the `-ota.zip` suffix. The published filename matches `spicy_e22p_i2c`. A node still advertising an older developer environment or a generic Seeed target may reject the filename. Check the installed target before updating; do not rename arbitrary firmware to bypass a target check. Protocol support in source is not a completed on-device compatibility test.
