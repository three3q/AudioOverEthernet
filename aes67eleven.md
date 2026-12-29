# AES67eleven

[GitHub repository](https://github.com/Gemini2350/aes67eleven) · [Project homepage](https://gemini2350.github.io/aes67eleven/)

AES67eleven is an open-source AES67 virtual soundcard for macOS and a headless Linux/Docker gateway. It combines PTP-disciplined RTP audio, NMOS control, a browser UI, and optional ST 2022-7 redundancy.

## Known features

### macOS virtual soundcard

- Provides a 64-input and 64-output Core Audio device at 48 kHz.
- Requires macOS 13 or later.
- Supports Apple Silicon and Intel Macs.
- Drives the device clock from PTP without sample-rate conversion in the audio path.
- Runs in the background with a menu-bar application and LaunchAgent.

### Audio networking

- Supports up to 64 senders and 64 receivers.
- Supports up to 8 channels per stream and 1 ms packet time.
- Supports L24 and L16 payload formats.
- Supports ST 2022-7 seamless redundancy on two network interfaces.
- Supports SAP announcement and discovery for networks containing non-NMOS devices.
- Includes four-deck WAV/MP3 playback and local receiver monitoring.

### NMOS and AMWA protocols

- IS-04 v1.3 Node
- IS-05 v1.1 Connection
- IS-08 channel mapping
- IS-09 System API client
- IS-12/MS-05 control
- IS-13 annotation
- BCP-008-01 and BCP-008-02 sender/receiver monitoring

## Installation

### macOS

Download the signed installer from the latest GitHub release, allow Local Network access when prompted, and select `AES67eleven` as the audio device in applications.

- Wired Ethernet is required for reliable PTP operation.
- PTP should not use Wi-Fi.
- Installation briefly interrupts system audio while Core Audio restarts.

### Linux and Docker

The Docker gateway is a headless playout and monitoring node for amd64 and arm64.

```sh
mkdir -p ~/aes67eleven
docker run -d --name aes67eleven --restart unless-stopped \
  --network host --cap-add SYS_NICE --ulimit rtprio=95 \
  -v ~/aes67eleven:/data \
  gemini2350/aes67eleven-gw:latest
```

Open `http://<host>:8180`. Host networking is required for multicast, PTP, and DNS-SD.

## Configuration

- The browser UI is available on port 8180.
- The NMOS Node API uses port 8081.
- Configuration is stored in the macOS application-support directory or under `/data/config.json` in Docker.
- Every Docker host needs its own unique `device.uuid_seed`.
- Docker Desktop on macOS or Windows does not provide suitable host multicast behavior.
- Bare-metal Linux is preferred over a virtual machine for PTP stability.

## Compatibility notes

- Relevant to AES67, Dante configured for AES67, ST 2110-30, NMOS, PTP, and ST 2022-7.
- The macOS implementation is a PTP-disciplined 48 kHz virtual audio device.

## Testing notes

_Reserved for hands-on testing notes._

## Known limitations

- Audio operates at 48 kHz only.
- A stream has a maximum of 8 channels.
- PTP uses software timestamping rather than hardware timestamping.
- The macOS daemon only runs while a user is logged in.
- Bare-metal Linux is preferred for the Docker gateway.

## License

MIT, with third-party component licenses noted in the repository.
