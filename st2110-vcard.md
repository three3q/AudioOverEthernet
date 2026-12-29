# st2110-vcard

[GitHub repository](https://github.com/Gemini2350/st2110-vcard)

`st2110-vcard` is a virtual SMPTE ST 2110 video and audio appliance for Linux. It uses Intel Media Transport Library and DPDK rather than presenting a virtual kernel video device such as `v4l2loopback`.

## Known features

### Media playback

- Plays files as PTP-paced ST 2110-20 video and ST 2110-30 audio.
- Supports playlists, looping, seeking, and live player status.
- Provides live MJPEG or JPEG previews.
- Reports repeated frames, skipped epochs, audio underruns, and A/V skew.

### Recording

- Captures incoming streams without running a player.
- Supports ProRes, FFV1, v210, and H.264 video.
- Records 24-bit PCM audio.
- Exposes recording status and dropped-frame counters.

### NMOS and control

- Registers as an NMOS node.
- Supports NMOS IS-04 and IS-05.
- Can be patched by an external NMOS controller.
- Provides REST endpoints for media, player, recorder, preview, status, and log operations.
- Provides a web GUI on port 8088.

## Installation

The installer first detects existing dependencies and can be run in simple or full pacing modes:

```sh
./install.sh                              # show detected prerequisites
./install.sh --simple --iface enp3s0f0    # minimal kernel-data-path setup
./install.sh --full --pf 0000:4b:00.0     # full MTL pacing setup
```

Simple mode uses MTL's kernel data path and can run with any NIC, but it does not provide ST 2110-21 narrow pacing. Full mode requires a suitable NIC/PF setup.

The repository expects the Intel Media Transport Library checkout beside the repository, or the location can be supplied through `MTL_DIR` or `--mtl-dir`.

## Testing

The repository provides Docker-based testing:

```sh
tests/run-in-docker.sh         # media path
tests/run-in-docker.sh nmos    # media path plus NMOS registry testing
```

The test environment covers playback, receiving, preview, recording, lip-sync measurement, injected errors, NMOS registration, IS-05 patching, and disconnection.

## REST API

Example endpoints include:

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/status` | Device, PTP, players, and recorder status |
| GET | `/api/media` | Available media files |
| GET | `/api/recordings` | Existing recordings |
| POST | `/api/player/{name}/play` | Start playback |
| POST | `/api/player/{name}/pause` | Pause playback |
| POST | `/api/player/{name}/stop` | Stop playback |
| POST | `/api/player/{name}/seek` | Seek within a file |
| GET | `/api/preview/{player\|recorder}/{name}/jpeg` | Get a preview frame |

## Compatibility notes

- Designed for ST 2110-20 video and ST 2110-30 audio on Linux.
- Uses PTP for media timing.
- Relevant to NMOS-controlled broadcast and AV-over-IP systems.

## Known limitations

- Requires Linux and Intel Media Transport Library support.
- Full ST 2110-21 narrow pacing requires the full hardware setup.
- Simple mode is intended for bring-up and 1080p testing rather than production pacing.
- An Intel MTL-compatible Linux environment is a prerequisite.

## License

GPL-2.0-or-later. The repository also notes that its NMOS binary linking can require GPL-3.0 when Apache-2.0 nmos-cpp components are combined.
