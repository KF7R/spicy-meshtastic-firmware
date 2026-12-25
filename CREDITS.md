# Credits and source provenance

The current standard 2.8.4 build uses official Meshtastic commit
`24904d026546b3cab49344010a1948474e725d2f` and the same ascendr E22P recipe credited
below. See [2.8.4 source and reproduction details](docs/E22P-2.8.4.md).
The historical PR10531 credits apply only to the separately labeled 2.8.2 experiment.

- **Meshtastic contributors**: firmware, radio/power handling, nRF52840 support, and the original Seeed XIAO kit variant. Source: https://github.com/meshtastic/firmware . The checked-in variant and original UF2 derive from commit `8e6a88d06f44cad26f1e8d7cd402939ccacb9b4c` (v2.8.1.8e6a88d).
- **ascendr**: published Spicy E22P hardware recipe, https://github.com/ascendr/firmware/tree/spicy-e22p , commit `cb718ee5ff294739232a5efefd4b53c8f6720af8`. Credit for D5 module enable, gain compensation 8 dB, and chip maximum 22 dBm belongs to that source.
- **Seeed Studio**: XIAO nRF52840 hardware and kit pinout.
- **EBYTE**: E22P radio module hardware.
- **RadioLib contributors, Adafruit nRF52 Arduino contributors, PlatformIO, and other upstream dependencies**: radio driver, framework, and build tools. Their respective copyright notices and licenses remain applicable.
- **KF7R**: repository maintenance and distribution of this custom build. Porting, build scripts and documentation were prepared with OpenAI Codex assistance; the 2.8.4 build and its documentation with Claude Code.

This is a community custom build; no endorsement by the projects or manufacturers above is implied. E22P and E22-900M33S 2W are distinct configurations.

## License and corresponding source

Meshtastic's GNU GPL version 3 license is included in LICENSE. Existing upstream notices are retained in the derived source files; dependency licenses are not replaced by this file. Repository-specific build scripts and documentation are provided under GPL-3.0-or-later.

For the original distributed binary, obtain official firmware commit `8e6a88d06f44cad26f1e8d7cd402939ccacb9b4c`, initialize its recursive submodules, and overlay this repository's `variants/nrf52840/spicy_e22p_i2c/` directory. Run `pio run -e spicy_e22p_i2c`. The source archive of that exact upstream revision is https://github.com/meshtastic/firmware/archive/8e6a88d06f44cad26f1e8d7cd402939ccacb9b4c.tar.gz ; use the Git checkout for recursive submodules and retain upstream dependency definitions.

Manual workflow builds record the exact upstream commit in verification.json and include the generated variant source with their artifacts. They may not reproduce the original UF2 byte-for-byte.

## 2.8.2 MQTT experiment

Credit to **ianmcorvidae** for [PR10531](https://github.com/meshtastic/firmware/pull/10531), head 40ac9fb1099680f93411786e82f0a471de5e1555, and the duplicate-uplink analytics design. The port here was adapted with Codex assistance to official Meshtastic d5f16191ca28b01b5024f590f04a67f25d66f1b1. It is not an upstream-approved merge or the original patch verbatim. New alpha authentication, routing and MQTT implementations remain credited to their Meshtastic contributors. See docs/PR10531-2.8.2.md for departures and source reproduction.
