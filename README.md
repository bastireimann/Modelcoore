# LOWTONE ModelCore

Free, open-source amp player for guitar and bass by LOWTONE AUDIO.

ModelCore plays amp profiles in the open `.ampack` format: neural captures of real
amps whose knobs (gain, EQ, master) actually work like on the original. Runs as a
VST3 plug-in in your DAW or as a standalone app with ASIO.

## Features
- Amp library (LOWTONE Archive) with skins per amp
- Preset browser: saves amp, knobs, cabinet, EQ in one preset
- Graphic 8-band parametric EQ after the cabinet
- Built-in cabinet IR or load your own
- Tuner for guitar and bass
- Windows (VST3, Standalone) and macOS (VST3, AU, Standalone)

Included amps: **The Nun** (guitar) and **LA RB 800** (bass).

## Build
See [README.txt](README.txt) – CMake + JUCE 8, built with `-DLOWTONE_PUBLIC=ON`.

## License
GNU AGPLv3 – see [LICENSE.txt](LICENSE.txt).
The names "LOWTONE AUDIO", "LOWTONE ModelCore", "LOWTONE Archive" and the logos are
not licensed as trademarks (see COPYRIGHT.txt).

© 2026 Sebastian Reimann / LOWTONE AUDIO · support@lowtoneaudio.com
