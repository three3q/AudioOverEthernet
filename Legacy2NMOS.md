# Legacy2NMOS

[GitHub repository](https://github.com/Gemini2350/Legacy2NMOS)

Legacy2NMOS is a bridge between legacy or Dante-based AES67 devices and AMWA NMOS. It runs as a Docker container or as a desktop application with a web UI.

## Purpose

- Register AES67 transmit flows from Dante devices as NMOS sources, flows, and senders.
- Expose Dante receive channels as NMOS receivers.
- Translate NMOS IS-05 patches into Dante receive-channel control commands.
- Discover SAP-announced AES67 streams and accept manually pasted SDP data.
- Provide NMOS monitoring and channel mapping interfaces for compatible controllers.

## Known features

### Dante integration

- Discovers Dante devices with mDNS and supports manually adding a device by address.
- Uses persistent device identifiers derived from MAC addresses.
- Registers Dante transmit flows as IS-04 v1.3 NMOS resources.
- Exposes Dante receive channels through IS-05.
- Supports receive latency, virtual receivers, and IS-08 channel mapping.
- Includes BCP-008-01 receiver monitoring and BCP-008-02 sender monitoring through IS-12.
- Can switch AES67 mode, rename or reboot devices, configure receive latency, and disable PTPv1.

### NMOS integration

- Discovers the NMOS registrar through unicast DNS-SD.
- Can use a manually configured registrar URL.
- Continues running when no registry is reachable and registers later when it becomes available.
- Supports persistent IDs and orphan cleanup.
- Provides IS-13 annotation support.

### Other inputs

- SAP announcements can be enabled for automatic sender discovery.
- SDP text or `.sdp` files can be added manually.
- The repository includes experimental support for Lawo and Cymatic/Archwave devices.

## Installation

### Docker

Docker is currently the main Linux deployment option:

```sh
docker run -d --name legacy2nmos \
  --network host --restart always \
  -v legacy2nmos-config:/config \
  gemini2350/legacy2nmos:latest
```

Open `http://<host>:8085/ui/`. Host networking is required for Dante mDNS discovery and SAP multicast traffic.

Docker Desktop on macOS or Windows is not recommended for full network discovery because it isolates host multicast traffic. Linux is the documented Docker host.

### Desktop or source

- Windows and macOS standalone builds can be created with PyInstaller.
- Linux supports headless and browser modes out of the box.
- Source execution uses Python and starts the web UI on port 8085 by default.

## Configuration

- The registrar is discovered automatically through DNS-SD or may be configured manually.
- Configuration and persistent IDs are stored in a Docker volume or in the platform application-data directory.
- SAP discovery is disabled unless enabled in settings.
- The default web UI and node API port is 8085.
- WebSocket port 8086 is used for IS-12 monitoring.

## Compatibility notes

- Designed for Dante/AES67/ST 2110-30 and AMWA NMOS networks.
- Parts of the NMOS-to-Dante receive path are reverse-engineered and should be verified against a test device.

## Testing notes

_Reserved for hands-on testing notes._

## License

No license is currently declared in the repository metadata or as a visible license file.
