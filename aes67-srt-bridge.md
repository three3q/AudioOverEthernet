# AES67/SRT Bridge

[GitHub repository](https://github.com/Gemini2350/aes67-srt-bridge)

The AES67/SRT Bridge transports AES67/ST 2110-30 multicast streams over SRT and represents both ends as NMOS resources. 
It is designed to connect isolated network sites without routing the media through an HTTP or NMOS control path.

## How it works

- A TX channel is an NMOS receiver.
- An NMOS controller patches the TX receiver to an AES67 sender.
- The bridge joins the multicast stream and sends it through `srt-live-transmit`.
- An RX channel receives SRT and publishes an NMOS sender on the remote AES67 network.
- The source SDP is transported over a separate SRT control link and is rewritten for the RX multicast destination.

The media essence does not pass through the bridge application itself. The bridge manages NMOS registration, SDP, multicast handling, SRT supervision, and monitoring.

## Known features

### TX and RX channels

- Several TX and RX channels per container.
- One SRT connection per audio channel.
- TX channels are patchable NMOS receivers.
- RX channels publish NMOS senders and flows.
- Supports source-specific multicast joins.
- Supports optional SRT FEC.
- Supports caller and listener modes per channel.

### NMOS

- IS-04 Node and registration
- IS-05 Connection API
- IS-12/MS-05 control
- IS-13 annotation
- BCP-008-01 and BCP-008-02 status monitoring
- Registry discovery through unicast DNS-SD, mDNS, or a manual URL
- Node and resource annotations persist across restarts

### RTP timestamp modes

The default mode passes RTP packets through unchanged.

- Pass-through is suitable when both sites share PTP time.
- Restamping shifts RTP timestamps to the receive host's local PTP time.
- Restamping requires PTP discipline on the receive host.
- Restamped SDP is published with `a=mediaclk:direct=0`.

## Installation

The project is intended for a Linux Docker host:

```sh
mkdir -p ~/aes67-srt-bridge
cd ~/aes67-srt-bridge
curl -fsSLO https://raw.githubusercontent.com/Gemini2350/aes67-srt-bridge/main/docker-compose.yml
docker compose up -d
```

In a Browser, open `http://<host>:8095/`.

Docker host networking is required for multicast, IGMP, NMOS endpoints, and media interfaces. Configuration is stored in `./data/config.json`.

## SRT configuration

Each channel can configure:

- Caller or listener mode
- SRT latency
- AES passphrase
- Stream ID
- FEC settings

The media link uses the configured SRT port. A second SRT link on the next port carries the source SDP once per second.

Example FEC format:

```text
fec,cols:10,rows:5
```

The same FEC value must be configured at both ends. FEC latency must fit inside the configured SRT latency.

## Status monitoring

IS-12 is exposed at:

```text
ws://<host>:8095/x-nmos/ncp/v1.0
```

TX channels use receiver monitors for multicast input and SRT state. RX channels use sender monitors for transmission and essence status.

The web GUI shows SRT RTT, bitrate, loss, retransmissions, dropped/belated packets, and FEC rebuild statistics.

## Compatibility notes

- Relevant to AES67 and ST 2110-30 audio networks.
- Relevant to **Dante** or other AES67 devices that provide compatible RTP streams.
- Relevant to PTP-synchronized facilities and SRT-wide-area links.

## Conformance and testing

The repository reports AMWA NMOS conformance testing for IS-04, IS-05, IS-12, BCP-008-01, and BCP-008-02.

Included test tools cover AES67 packet generation, packet checking, RTP comparison, and IS-12 probing.

## Known limitations

- Host networking is mandatory on Linux.
- Both sides should run compatible bridge versions.
- Only the first SDP media section is handled.
- PTP restamping requires a correctly disciplined receive host.
- SRT links require both UDP ports to be reachable.
- Docker Desktop on macOS/Windows does not provide the required host network behavior.

## License

MIT, see [LICENSE](https://github.com/Gemini2350/aes67-srt-bridge/blob/main/LICENSE).
