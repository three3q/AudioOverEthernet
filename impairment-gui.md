# Impairment Control GUI for Arista

[GitHub repository](https://github.com/Gemini2350/impairment-gui)

Impairment Control GUI is a Dockerized browser application for failover and resilience testing of two ST 2110 network legs. It controls packet loss, jitter, PTP grandmaster port state, and a Philips Hue smart plug through a local web interface.
Needs arista switch. 
Consise but no comments.

## Known features

- Tests LEG A and LEG B independently.
- Applies multicast packet-loss limits through Arista switch storm-control settings.
- Routes selected traffic through a single p-cap device for jitter impairment.
- Moves switch ports between normal and jitter VLANs.
- Reads active VLAN and switch-port state from the switch.
- Sends impairment values to pcap instances.
- Includes a p-cap ping/status check and resend control.
- Shuts down or restores the PTP grandmaster port on an Arista switch.
- Switches a Philips Hue smart plug through the local Hue bridge API.
- Pairs the application with a Hue bridge and lists available plugs or lights.
- Persists configuration and switch state in `./data/config.json`.

## Installation

The primary deployment is Docker Compose:

```sh
docker compose up -d --build
```

Open `http://<docker-host>:9080`.

For local testing, Flask can also be started directly:

```sh
pip install flask
python3 app.py
```

## Configuration

The setup page can configure:

- p-cap address, minimum delay, jitter value, and instance
- Packet-loss kilopackets-per-second limit
- Normal and jitter VLANs
- Arista switch address and leg port interfaces
- Leg labels
- Hue bridge address

The application reads live switch state and can resend configured jitter values and storm-control state.

## Compatibility

- Designed for ST 2110 resilience and failover testing.
- Uses Arista EOS eAPI for switch storm-control, VLAN, and PTP port operations.
- Uses a p-cap impairment device through `/api/p_cap/instances/{instance}/mode_command`.
- Uses the local Philips Hue bridge API for smart-plug control.

## Known limitations

- Requires compatible Arista switch equipment and p-cap hardware for the corresponding impairment functions.
- Jitter testing uses a shared p-cap device and VLAN switching, with one selected leg impaired at a time.
- Hue control requires a local bridge and may require pairing through the setup interface.
- Configuration may affect live switch ports and PTP availability; use only in a controlled test environment.
- No license is currently declared in the repository metadata or as a visible license file.

## License

No license is currently declared in the repository metadata or in a visible repository license file.
