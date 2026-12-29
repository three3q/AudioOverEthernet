# LatencyMeasurement

[GitHub repository](https://github.com/Mono-Gen/g2g-sync-tester)

G2G Sync Tester is a Windows glass-to-glass latency test-pattern generator for digital signage and distributed video systems. It runs on the encoder-side PC and displays a synchronized millisecond clock, frame counter, periodic full-screen flash, and audio click for comparing delay across multiple decoders and displays.

## Known features

- Shows a large millisecond wall-clock value and a secondary frame counter.
- Derives the frame counter from wall-clock time and the detected display refresh rate.
- Generates periodic full-screen white flashes and an associated audio marker.
- Uses wall-clock multiples for flash timing, independent of app restart timing.
- Supports windowed configuration and borderless fullscreen on the monitor containing the app window.
- Reads monitor identity and refresh-rate information in the settings panel.
- Stores settings in `config.ini` beside the executable.
- Requires no command-line arguments or installer.

## Installation

The current release is Windows-only:

```powershell
pwsh scripts/build.ps1
```

The build script produces a Windows GUI-subsystem executable in `dist/`. Copy the executable to a writable folder and run it directly. The first launch opens in windowed mode.

## Recommended workflow

1. Start the app on the PC that feeds video into the distribution system.
2. Adjust the clock, frame counter, flash interval, and audio marker in windowed mode.
3. Confirm the detected refresh rate for the target monitor.
4. Use F11 or the fullscreen button before sending the output into the distribution path.
5. Compare the millisecond clock and frame counter visible on decoder/display endpoints at the same physical moment.
6. Use the optional flash and audio click to compare relative video and audio delay across paths.

## Compatibility

- Windows with Go 1.25 or later for source builds.
- Digital-signage, encoder/decoder, AV-over-IP, and other distributed video workflows.
- Optional audio comparison through the Windows default audio output device.
- Configured refresh rates from 1 Hz to 120 Hz are represented by the frame counter when detection succeeds.

## Known limitations

- macOS is deferred because the current Ebiten build path requires macOS-specific cgo and Objective-C tooling.
- This is a relative visual/audible test tool; it does not perform automatic camera-based measurement or logging.
- Borderless-window fullscreen uses the Windows desktop compositor, which can add variable DWM delay that is not visible to the app.
- Variable-refresh-rate displays report the configured ceiling rather than the instantaneous scanout rate.
- Video and audio may leave the PC through separate GPU and audio pipelines and are not guaranteed to be simultaneous.
- The frame counter is derived from wall-clock time and display refresh data; it does not independently detect dropped frames on the test PC.
- Settings must be writable beside the executable; protected folders such as Program Files can prevent `config.ini` from being saved.

## License

No license is currently declared in the repository metadata or as a visible license file.
