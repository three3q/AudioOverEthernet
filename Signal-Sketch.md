# Signal-Sketch

[GitHub repository](https://github.com/Mono-Gen/Signal-Sketch)

Signal-Sketch is a browser-based diagram editor for audio, video, control, and network system designs. It is intended for proposal drawings and design documents that need devices, ports, routed connections, legends, and exportable cable lists.

## Known features

- Places devices and editable port groups on a diagram.
- Routes port-to-port connections orthogonally and colors lines by signal type.
- Highlights suspicious input/input, output/output, or cross-signal-family connections.
- Supports cable-end connector labels and per-device information boxes.
- Provides multiple pages and cross-page destination tags.
- Tracks existing, new, and to-be-removed device status.
- Supports grouping frames, editable legends, sub-signals, quantity devices, alignment, and spacing.
- Imports an initial device list from CSV.
- Exports JSON, SVG, PNG, and device/cable CSV lists.
- Lets users add PNG, JPEG, or WebP images to devices.
- Provides English and Japanese interfaces.
- Runs entirely from a single browser HTML file.

## Installation

End users need only Edge or Chrome. Open the generated `dist/index.html` file.

Developers need Node.js:

```sh
npm ci
npm run typecheck
npm test
npm run build
npm run audit
```

The build creates a self-contained `dist/index.html`.

## Compatibility

- Audio, video, control, LAN, AES67, Dante, ST 2110, SDI, USB, HDMI, and mixed system diagrams.
- JSON save/open, SVG and PNG exports, and CSV device/cable imports and exports.
- Desktop browsers; no server or backend is required.

## Known limitations

- It is a working prototype with a provisional project name.
- Direct `.pptx` export is not available.
- SVG output keeps text as text, but embedded device-image support in PowerPoint has not been verified; PNG is the safer export for images.
- Open diagram files only from trusted sources.

## License

MIT for Signal-Sketch, with bundled maxGraph under Apache License 2.0.
