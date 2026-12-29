# ATSB - All The Stage Boxes

[GitHub repository](https://github.com/riegergogi2001/atsb)

ATSB provides **SoundGrid and Dante** firmware for Behringer and Midas stageboxes.
Also included, a Flasher for installing it over USB and restoring the original firmware. 
It is based on OpenStagebox and also includes an in-development macOS virtual sound card for AoIP/Dante-compatible networks.

## Known features

- Provides SoundGrid and AoIP/Dante-compatible firmware alternatives for supported stageboxes.
- Installs matched firmware over USB and restores the original official firmware.
- Detects the stagebox model and hardware revision before offering firmware.
- Includes gain, 48 V, input/output, network, clock, and web-interface support where the firmware is implemented.
- Supports redundant network operation in some AoIP firmware and provides a macOS virtual sound card.
- Includes warning, validation, troubleshooting, and test documentation for each supported box.

## Installation

Download ATSB Flasher from the project releases. macOS releases are provided for Apple Silicon and Intel Macs; Windows builds must be compiled on Windows.

Before writing firmware:

1. Download the official update file for the exact stagebox model.
2. Confirm the hardware revision with ATSB Flasher.
3. Use the firmware marked for that exact model and revision.
4. Keep USB and power connected until the flasher reports that writing is complete.
5. Use the original firmware to restore the device when required.

Detailed instructions are in the upstream user guide and troubleshooting documentation.

## Compatibility

- Behringer SD8, SD16, S32, and S16 stageboxes.
- Midas DL32, DL8, and DL16 stageboxes.
- Waves LV1/SoundGrid and AoIP/Dante-compatible workflows.
- macOS 14.4 or later for ATSB Flasher and the in-development virtual sound card.
- AES50, Ethernet, PTP, FPGA, and USB update modes.

## Known limitations

- Not intended for live events or critical use.
- Real-unit validation varies by model and revision; many firmware images are simulated or untested.
- Writing firmware can make a stagebox unusable and may void its warranty.
- 48 V phantom power and full-scale output faults require caution; disconnect loudspeakers and protect hearing during tests.
- Stageboxes contain mains voltage and must not be opened without appropriate qualification.
- Some network firmware has no password and should run on an isolated network.
- Passive PoE or PoE equipment can damage AES50-style network ports.
- AES50 does not continue to work while these alternative firmware modes are active.
- AoIP, gain, 48 V, clock redundancy, and long-duration operation remain untested on many box/revision combinations.

## License

PolyForm Noncommercial License 1.0.0