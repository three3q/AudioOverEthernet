# Multicast-Bridge

[GitHub repository](https://github.com/Mono-Gen/Multicast-Bridge)

Multicast-Bridge is a high-performance UDP multicast tunneling and forwarding tool written in Go. It accepts multicast traffic at one site, transports it over secure unicast UDP connections, and re-emits it as multicast at the destination.

## Known features

- Forwards UDP multicast streams across networks or locations.
- Supports sender and receiver modes with loopback testing.
- Uses AES-GCM encryption and PBKDF2 key derivation.
- Includes challenge-response authentication.
- Uses Reed-Solomon forward error correction to recover dropped packets.
- Reports throughput, latency, packet loss, and session statistics.
- Provides strict startup validation with diagnostic error codes.
- Supports YAML configuration or command-line arguments.
- Includes Windows firewall guidance, Linux systemd integration, and macOS builds.

## Installation

Build from source:

```sh
go build -o multicast-bridge main.go
```

Precompiled binaries and configuration templates are available from the upstream project releases.

## Quick start

Start a sender:

```sh
./multicast-bridge send --config send.yaml
```

Start a receiver:

```sh
./multicast-bridge recv --config recv.yaml
```

Loopback test:

```sh
./multicast-bridge recv --loopback --sender 127.0.0.1:5100 --multicast 239.0.0.1:5004
./multicast-bridge send --loopback --target 127.0.0.1:5101 --interface 127.0.0.1
```

## Compatibility

- UDP multicast and unicast networks.
- AES67 and other RTP multicast workflows.
- Windows, Linux, and macOS.
- Encrypted and FEC-protected transport across routed or lossy links.

## Known limitations

- Sender and receiver clocks must be synchronized; authentication uses high-precision Unix nanoseconds.
- Configuration files may contain plaintext passphrases and should be kept private.
- The unencrypted payload size is limited to 1438 bytes to avoid UDP fragmentation.
- Keepalive and session behavior must be considered for interrupted or delayed network paths.

## License

No license is currently declared in the repository metadata or in a visible license file.
