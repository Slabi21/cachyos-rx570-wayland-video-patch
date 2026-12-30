# AMD Radeon RX 570 failure under Wayland: AMDGPU reset investigation and beta workaround

Short, reproducible technical report about a serious AMDGPU failure affecting an
AMD Radeon RX 570 during a Wayland session with Hyprland/Aquamarine. The
original sequence included a `ring comp_1.0.1 timeout`, BACO/GPU reset, VRAM
loss, subsequent GPU/VM faults, `radeonsi_drv_video.so` crashes, and later
Hyprland/Aquamarine failure.

The evidence points to a failure in the RX 570 Wayland/DRM graphics path. An
MP4 wallpaper running in Ryogami was the reproducible workload that triggered
the failure; it is not the general subject of this project and is not proven
to be the root cause.

The current working hypothesis is an interaction between the accelerated
Qt Multimedia/FFmpeg video path, VA-API/radeonsi, DMA-BUFs, synchronization
fences, and DRM/KMS presentation.

This repository documents two separate environment patches:

1. `91-rx570-wayland.conf` — keeps the RX 570 selected as the primary DRM GPU
   for Wayland/Hyprland in this multi-GPU setup. This is a prerequisite for a
   controlled test environment, not the main crash workaround.
2. `92-rx570-wayland-video-safe.conf` — disables Qt Multimedia/FFmpeg hardware
   video decoding. This is the main beta workaround that reduced the observed
   crash trigger while preserving the RX 570 selection and 3D acceleration.

This repository shares the investigation, summarized evidence, A/B results, and
an optional portable AMDGPU/DRM monitor so that others can review, reproduce,
and improve the isolation of the problem.

**Status: beta.** The video workaround is in beta and is not a definitive
solution or an upstream fix.

## Usage warning

The patches are provided without guarantees and are used at the user's own
risk. The author is not responsible for data loss, instability, graphics
failures, hardware damage, session interruptions, or any other harm that may
result from using them. Review the contents and keep the rollback procedure
available before applying either patch.

## The two patches

| File | Role | What it changes |
|---|---|---|
| `91-rx570-wayland.conf` | GPU-selection prerequisite | Selects the RX 570 for Wayland/Hyprland through `AQ_DRM_DEVICES`. It does not fix the crash by itself. |
| `92-rx570-wayland-video-safe.conf` | Main beta workaround | Disables Qt Multimedia/FFmpeg hardware video decoding while preserving 3D acceleration and the selected GPU. |

### 1. GPU-selection prerequisite

`91-rx570-wayland.conf` contains:

```ini
AQ_DRM_DEVICES=/dev/dri/ryoku-gpu-0000-01-00-0
```

Its purpose is to keep the RX 570 as the selected DRM GPU for the Wayland and
Hyprland session. It is useful for keeping the GPU fixed during reproduction
and A/B testing. It is not the main workaround for the `comp_1.0.1` timeout.

This device path is machine-specific. Do not copy it to another system unless
the path exists and identifies the intended RX 570.

### 2. Main video workaround

`92-rx570-wayland-video-safe.conf` contains:

```ini
QT_FFMPEG_DECODING_HW_DEVICE_TYPES=,
```

Its purpose is to disable hardware video decoding in Qt Multimedia when it
uses the FFmpeg backend. This avoids the accelerated video path implicated in
the observed Ryogami failure while preserving the compositor's 3D
acceleration, Wayland, and the RX 570 selection from patch 91.

The variable does not control video decoding in Firefox, Chromium, mpv, VLC,
GStreamer, or applications using another video backend. Disabling hardware
decoding may increase CPU usage, power consumption, and thermal load.

## Context

- System: CachyOS rolling.
- Kernel: `6.18.68-1-cachyos-lts`.
- Mesa: `26.3.3`.
- Affected GPU: AMD Radeon RX 570 Polaris10, PCI `01:00.0`, `renderD128`, 8 GiB.
- Present iGPU: AMD Renoir, PCI `05:00.0`, `renderD129`.
- Session: Wayland with Hyprland; Ryogami and Quickshell.
- GPU selection preserved during testing by patch 91:
  `AQ_DRM_DEVICES=/dev/dri/ryoku-gpu-0000-01-00-0`.

## Portability and scope

These patches are not exclusive to CachyOS, but they are not universal and
must be adapted to the target environment.

Patch 91 can work where the compositor honors `AQ_DRM_DEVICES` and the
specified DRM device path exists. The path is system-specific; identify the
correct GPU device on another machine instead of copying it blindly.

Patch 92 may work on other distributions when all of the following are true:

- the application uses Qt Multimedia 6;
- Qt Multimedia uses the FFmpeg backend;
- the Qt version honors `QT_FFMPEG_DECODING_HW_DEVICE_TYPES`.

The `~/.config/environment.d/` location depends on how the graphical session
loads environment variables. On another distribution, use the equivalent
session-manager mechanism, application launcher, or compositor configuration
as appropriate.

Neither patch changes monitor resolution or refresh rate. Patch 91 controls
which DRM GPU Wayland/Hyprland selects; patch 92 does not change that
selection. The patches also do not automatically affect applications using
GStreamer, Chromium, Firefox, mpv, VLC, or other video backends.

## Installation

Install the files as separate session-environment patches:

```sh
mkdir -p ~/.config/environment.d
install -m 644 91-rx570-wayland.conf \
  ~/.config/environment.d/91-rx570-wayland.conf
install -m 644 92-rx570-wayland-video-safe.conf \
  ~/.config/environment.d/92-rx570-wayland-video-safe.conf
```

Before installing patch 91 on another machine, verify that its
`AQ_DRM_DEVICES` path exists and identifies the intended GPU. Patch 92 should
be installed only for applications that use Qt Multimedia with the FFmpeg
backend.

Restart the graphical session after installation so that Wayland/Hyprland and
the affected applications inherit the new environment. Do not change the
monitor configuration as part of this test.

## Rollback

To restore the previous behavior, remove the patches you no longer want and
restart the graphical session:

```sh
rm ~/.config/environment.d/92-rx570-wayland-video-safe.conf
rm ~/.config/environment.d/91-rx570-wayland.conf
```

Removing patch 92 restores the previous Qt hardware-decoding policy. Removing
patch 91 returns GPU selection to the session's default behavior and may cause
Wayland/Hyprland to select a different GPU on a multi-GPU system. If only the
video workaround is being tested, remove patch 92 while keeping patch 91 so
the selected GPU remains fixed.

## Compatibility and scope

This project is compatible with Arch Linux and CachyOS, but it is not
Arch-specific and is not distributed as an Arch package or AUR package.

Patch 92 uses the Qt Multimedia/FFmpeg environment variable
`QT_FFMPEG_DECODING_HW_DEVICE_TYPES=,`. It may also be tested on other Linux
distributions where the application uses a compatible Qt FFmpeg backend.

Patch 91 uses `AQ_DRM_DEVICES`, an Aquamarine/Hyprland environment variable.
It is only relevant to compositors using Aquamarine and must be adapted to the
user's own stable DRM device path. Do not copy the RX 570 path from this
repository unchanged.

The `environment.d` installation method requires a systemd user environment.
The patches do not change kernel packages, Mesa packages, display resolution,
or refresh rate.

The portable monitor is a Linux diagnostic tool. It requires Bash, systemd,
sudo, journal access, and the relevant AMDGPU/DRM interfaces. It is not a
universal fix and does not guarantee recovery from GPU hangs.

## Portable AMDGPU/DRM test monitor

This repository also includes an optional diagnostic monitor under
`tools/amdgpu-sync-monitor-portable/`. It is a test instrument, not a third
patch and not a crash fix. It records AMDGPU/DRM evidence while the A/B tests
are running: sysfs metrics, debugfs snapshots, DRM clients, tracefs events,
kernel journal lines, and coredump metadata.

The monitor is portable across Linux systems with AMDGPU, but availability of
debugfs, tracefs, journal access, and individual counters depends on the kernel
and the user's permissions. It runs through a temporary systemd service and
does not install a permanent service or change AMDGPU parameters.

From the monitor directory:

```sh
cd tools/amdgpu-sync-monitor-portable
chmod +x amdgpu-sync-monitor amdgpu-sync-monitor-root
./amdgpu-sync-monitor doctor
./amdgpu-sync-monitor start --pci 0000:01:00.0 --duration 300
```

Use `--duration 0` for a capture that continues until
`./amdgpu-sync-monitor stop`. Keep patch 91 active in both A/B runs so that
the RX 570 remains selected. Run the baseline without patch 92, then install
patch 92, restart the graphical session, and repeat the same workload.

Monitor output is intentionally excluded from the public package. Raw output
may contain process names, usernames, paths, device identifiers, kernel logs,
and coredump metadata. Sanitize every result before sharing it; never upload
the generated log directory or complete logs.

## Timeline of the main incident

All times are local.

- **29/12 23:39:02** — Quickshell terminated with `SIGSEGV` in
  `QQuickLoader::setSourceUrlHelper()`/`setSource()`. This is classified as a
  separate QtQuick/QML incident.
- **23:40:50–23:40:58** — 100 pending fences were observed continuously. The
  RX 570 was using approximately 1.04 GiB of 8 GiB and reached 60–61 °C; there
  is no indication of VRAM exhaustion.
- **23:41:00** — AMDGPU reported a `comp_1.0.1` timeout, with `ryogami-live`
  as the implicated process, followed by reset start and a BACO reset.
- **23:41:01** — `VRAM is lost due to GPU reset`,
  `device wedged, but recovered through reset`, and a subsequent VM fault
  appeared.
- **23:41:01–23:41:02** — `ryogami-live` terminated inside
  `radeonsi_drv_video.so`; Hyprland terminated later in its rendering path
  and Aquamarine.
- **23:41:02** — `atomic remove_fb failed with -22` was recorded and the
  graphical session terminated.

## Working hypothesis

```text
ryogami-live / Qt Multimedia / FFmpeg / VA-API / radeonsi
        -> DRM/KMS presentation DMA-BUFs and fences
        -> work blocked on ring comp_1.0.1
        -> AMDGPU BACO reset and VRAM loss
        -> invalid graphics resources and subsequent VM fault
        -> Ryogami and then Hyprland/Aquamarine failure
```

This hypothesis is an isolation priority, not a definitive attribution. The
implicated process and Ryogami coredump point to the video path, but an
application coredump alone does not prove a kernel or Mesa bug.

## Pre/post comparison (operational A/B)

### A — Original condition

- Patch 91 kept the RX 570 selected for the Wayland/Hyprland session.
- MP4 wallpaper active in Ryogami.
- Hardware video decoding available because patch 92 was absent.
- The `comp_1.0.1` timeout, BACO reset, VRAM loss, `device wedged`, subsequent
  faults, and session failure occurred.

### B — Main workaround

- Patch 91 remained active, keeping Wayland/Hyprland on the RX 570.
- Patch 92 made Ryogami inherit `QT_FFMPEG_DECODING_HW_DEVICE_TYPES=`.
- Wayland, Hyprland, GPU selection, and monitors were kept unchanged.
- The `motionbgs-5178.mp4` wallpaper remained active for approximately
  120 seconds.
- No new `GPU fault`, `ring timeout`, BACO, VRAM loss, or visible signal loss
  appeared.
- No new graphics coredumps appeared during the test.
- Outputs remained unchanged: HDMI-A-1 at 1920×1080@60 Hz and DP-3 at
  1920×1080.

This comparison is mitigation evidence, not a statistical test or proof of
causality. The test was short and still needs repeated runs under a controlled
protocol.

## Post-workaround validation

After applying patch 92 while keeping patch 91 active:

- no new `GPU fault` was observed;
- no new `ring timeout` was observed;
- no BACO reset was observed;
- no VRAM loss was observed;
- no visible signal loss was observed;
- monitor resolution and refresh rate remained unchanged;
- two suspend cycles showed no AMDGPU/DRM faults, apart from the normal
  suspend-related `PCI CONFIG reset`.

The post-workaround video test lasted approximately 120 seconds. This is
evidence of mitigation, not a guarantee that the issue is permanently solved.

## Suspend/resume and Quickshell: separate incident

Two suspend cycles were performed:

- 11:06:16–11:06:57.
- 11:13:14–11:20:10.

Both showed only the normal suspend-related `PCI CONFIG reset`; there was no
GPU fault, ring timeout, BACO, or VRAM loss. A privileged AMDGPU/DRM monitor
also recorded no AMDGPU/DRM errors during the second cycle.

Quickshell did crash after resume in
`QQuickLoader::setSourceUrlHelper()`/QtQuick/QML, accompanied by invalid-
context QML warnings. The report mentions both GPUs, but this does not prove
that the crash was an RX 570 reset. This must be investigated as an independent
QtQuick/QML issue and must not be conflated with the severe `comp_1.0.1` RX 570
crash.

## Limitations

- The ultimate cause has not yet been isolated between Ryogami/FFmpeg,
  Mesa/VA-API, DMA-BUF/fence import, and AMDGPU/the kernel.
- Patch 91 fixes GPU selection for this test environment but is not a repair
  for the underlying crash.
- The post-workaround test lasted approximately 120 seconds and was not a
  long or statistically controlled repetition.
- The same workload still needs to be tested with VA-API outside the Wayland
  presentation path.
- Patch 92 does not control Firefox, Chromium, mpv, VLC, GStreamer, or other
  non-Qt/FFmpeg video paths.
- No complete coredump, complete log, process identifier, session identifier,
  or unnecessary personal path is included.
- The post-resume Quickshell crashes were not fixed by these patches and are
  outside their scope.

## Next steps

1. Repeat the scenario with patch 92 present and absent while keeping patch 91,
   the compositor, GPU, monitors, and wallpaper fixed, using multiple
   iterations and a longer test window.
2. Test the same video with hardware decoding outside Ryogami's presentation
   path to separate VA-API from DMA-BUF/fences.
3. Keep only sanitized journal excerpts: versions, ring timeout, reset, and
   implicated process; do not attach coredumps or complete logs.
4. Investigate the post-resume QtQuick/QML crash separately with a minimal
   reproduction, without attributing it to AMDGPU unless direct evidence
   appears.
5. If the failure reproduces without patch 92, prepare a component-specific
   report with exact versions and a minimal reproduction.

## Excluded material

Full coredumps, complete Quickshell reports, complete kernel logs, process
identifiers, coredump hashes, user paths, and private screenshots remain local
and are not part of this package.
