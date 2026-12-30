# Portable AMDGPU/DRM test monitor

Portable diagnostic tool for investigating graphics crashes on Linux systems
using AMDGPU, Wayland, and DRM/KMS. It records sysfs metrics, AMDGPU debugfs
snapshots, DRM clients, tracefs events, kernel journal lines, and a list of
coredumps created during the capture.

The monitor does not change AMDGPU parameters, hide kernel errors, or install
a permanent service. It may mount debugfs/tracefs when needed and unmounts
only filesystems that it mounted itself.

This is a diagnostic tool, not a crash fix. Use it to collect comparable
evidence while testing the two environment patches in the parent repository.

## Requirements

- Linux with the `amdgpu` driver and `/sys/class/drm`.
- Bash, systemd (`systemd-run`, `systemctl`, `journalctl`), `sudo`, and
  `mountpoint`.
- Administrator permissions for debugfs/tracefs and the kernel journal.
- `fuser` and `coredumpctl` are optional.

## Installation

From this directory:

```bash
chmod +x amdgpu-sync-monitor amdgpu-sync-monitor-root
./amdgpu-sync-monitor doctor
```

The tool is intended to run directly from the repository; it does not need a
system-wide installation.

## Usage

By default, the monitor selects the AMDGPU device with the most VRAM. To pin
the RX 570 used in this report:

```bash
./amdgpu-sync-monitor start --pci 0000:01:00.0 --duration 300
```

Use `--duration 0` to capture until it is stopped:

```bash
./amdgpu-sync-monitor start --pci 0000:01:00.0 --duration 0
```

The capture runs as a temporary systemd service and survives the terminal
closing. `Ctrl+C` only closes the journal view. Stop the capture with:

```bash
./amdgpu-sync-monitor stop
```

Other commands:

```bash
./amdgpu-sync-monitor status
./amdgpu-sync-monitor logs
```

Use `--card cardN` or `--pci 0000:BB:DD.F` to select a specific AMDGPU. Use
`--output DIR` to choose a different output root.

## A/B test protocol for this repository

Keep `91-rx570-wayland.conf` active in both runs so the compositor keeps the
RX 570 selected.

1. **A — baseline:** run the monitor with `92-rx570-wayland-video-safe.conf`
   absent, then reproduce the Ryogami MP4 scenario.
2. **B — workaround:** install `92-rx570-wayland-video-safe.conf`, restart the
   graphical session, run the monitor again, and repeat the same scenario.
3. Compare the sanitized results for GPU faults, ring timeouts, BACO, VRAM
   loss, signal loss, and compositor failures.

Keep compositor, GPU, monitors, wallpaper, and test duration fixed between A
and B. The monitor observes and records; it does not repair a GPU hang.

## Output files

Results are stored by default under:

```text
./amdgpu-sync-monitor_logs/session_TIMESTAMP/
```

Use `--output DIR` to select another root. Typical files include:

- `metrics.tsv` — activity, VRAM, GTT, runtime, DPM, and temperature.
- `kernel-live.log` — kernel journal lines during the capture.
- `incident-events.log` — lines that triggered forensic snapshots.
- `debugfs-amdgpu_*.log` — AMDGPU debugfs snapshots.
- `trace.log` — DRM/AMDGPU/dma-fence events when tracefs is available.
- `drm-clients.log` — processes with open DRM devices.
- `coredumps-at-session-end.log` — coredumps listed since capture start.
- `kernel-at-session-end.log` — the final kernel journal for the capture.

## Privacy and publication

Do not publish raw monitor output. Logs may contain process names, usernames,
paths, device identifiers, kernel messages, and coredump metadata. Review and
sanitize every file before sharing it. The output directory is excluded by
`.gitignore`; only the monitor source and documentation belong in the public
repository.

## Limitations

Automatic detection selects the AMDGPU with the most VRAM, which often is the
discrete GPU but is not guaranteed to be the desired device. Use `--pci` or
`--card` on systems with a different topology. Availability of debugfs,
tracefs, journal access, and individual counters varies by kernel and
permissions.

The monitor does not guarantee recovery from a GPU hang and does not replace a
component-specific upstream bug report.
