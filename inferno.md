# Inferno-AoIP

[GitLab repository](https://gitlab.com/lumifaza/inferno) · [GitHub mirror](https://github.com/teodly/inferno)

Inferno is an unofficial, experimental Linux implementation of the Dante protocol in Rust. It can receive and send audio to Dante devices and virtual devices, and is intended for non-critical use. The project describes its current maturity as alpha and does not recommend it for serious applications.

## Known features

- Sends and receives audio to and from Dante devices.
- Provides a virtual soundcard for ALSA, with PipeWire support noted by the project.
- Includes Inferno2pipe, a command-line audio capture tool that writes samples to a named pipe or raw file.
- Supports routing through the Dante Controller patchbay.
- Implements Dante device behavior using a Rust library.
- Supports PTPv1 and PTPv2 clocking through the project's Statime integration.

## Compatibility

- Linux on x86_64 and aarch64, including Raspberry Pi systems.
- Direct audio backend: ALSA.
- Tested by the project with a range of Dante hardware, Dante Virtual Soundcard, and Dante Controller.
- Not compatible with AES67 streams according to the project's feature comparison.

## Installation

See the upstream [README](https://gitlab.com/lumifaza/inferno/-/blob/dev/README.md)

## Known limitations

- The implementation is experimental; some protocol details may be incomplete.
- Clock configuration is an important part of setup.
- Inferno2pipe recording is driven by incoming media flows and pauses when no channel is connected.
- The project is unofficial and is not authorized or endorsed by Audinate.

## License

Dual-licensed under GPL-3.0-or-later and AGPL-3.0-or-later