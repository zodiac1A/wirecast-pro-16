<div align="center">

# Wirecast Pro 16: Multi-Camera Live Production & Streaming Suite Windows Desktop Client

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://zodiac1A.github.io/wirecast-pro-16/)

[![ps-core](https://img.shields.io/badge/ps--core-script-84cc16?style=flat&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/os-windows_11-a3e635?style=flat&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/channel-maintained-2ea44f?style=flat&labelColor=0d1117)]()

</div>

---

Wirecast Pro 16 is a layered live production switcher for Windows 10 and 11 that composites multiple cameras, screen captures, and remote guest feeds into a single switched program output for simultaneous streaming and recording. Each source occupies its own configurable layer within reusable scene presets, with transitions, titles, and lower thirds applied live on the program bus in real time. The application targets broadcast operators, worship teams, esports producers, and corporate AV staff who require deterministic multi-destination output, per-source ISO recording, and reproducible scene layouts from a single workstation. Hardware encoder offload to NVENC, QSV, or AMF reduces CPU pressure during multi-destination sessions, while NDI and virtual camera output expose program and preview feeds to other applications on the LAN or locally. This document covers system requirements, configuration paths, encoding behavior, keyboard shortcuts, command-line flags, and field troubleshooting for the Windows build.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Layered Scene Compositing** — stacks camera feeds, screen and window captures, NDI inputs, and remote guest calls into reusable scene presets with independent per-layer transforms, opacity, and z-order controls.
- **Switched Program Bus** — routes preview and program outputs independently, applying cuts, dissolves, wipes, stingers, and 3D transitions in real time without re-rendering individual sources.
- **Simultaneous Multi-Destination Output** — delivers the composited program feed to several RTMP/RTMPS endpoints and custom ingest targets concurrently from a single session.
- **Per-Source ISO Recording** — writes clean isolated files for each active input alongside the program recording, preserving source material for post-event editing.
- **Remote Guest Ingest** — integrates remote callers through guest link and conferencing workflows with per-guest audio and video routing, buffering controls, and independent level adjustment.
- **Title and Lower Third Editor** — constructs reusable title templates with bound text fields, live scoreboard data, and animation presets applied directly on the program bus.
- **NDI and Virtual Camera Distribution** — exposes program and preview feeds to other applications locally or across the LAN for monitoring, recording, or secondary processing.
- **Hardware Encoder Offload** — delegates H.264 and H.265 encoding to NVENC, QSV, or AMF adapters, reducing CPU pressure during multi-destination streaming and ISO capture.
- **Deterministic Scene Recall** — restores full layer layouts, device bindings, and transition states from saved documents for repeatable recurring broadcasts.
- **Audio Routing Matrix** — assigns per-source gain, delay, and mute states with dedicated monitoring paths for guest and local inputs.

## How It Works

Wirecast Pro 16 operates on a scene-based compositing pipeline in which every live input is treated as an independent layer rather than a fixed input slot. The application maintains two parallel buses, preview and program, and the production operator stages the next look on preview before committing it to program with a transition or a hard cut. Compositing is executed on the GPU, so layer transforms, opacity blending, and title overlays are resolved in real time without re-encoding individual sources.

Each incoming source is normalized on arrival. Camera feeds, capture-card inputs, NDI senders, window and browser captures, and remote guest streams are decoded into a common internal frame format, then routed into the scene graph where layer ordering, scaling, cropping, and color correction are applied per source. Because normalization happens upstream of the scene graph, a single source can appear in multiple scenes with different framing without duplicating the capture session.

The program bus is the single authoritative output. Transitions are executed by the switcher engine between preview and program, and the resulting composited frame is distributed simultaneously to all configured outputs: streaming destinations, the local program recorder, and any exposed virtual camera or NDI feed. ISO recording taps each source ahead of the compositor, so per-input files remain clean even when the program feed carries layered graphics or picture-in-picture arrangements.

Encoding is decoupled from compositing. The compositor delivers frames to per-output encoder pipelines, each with independent resolution, bitrate, keyframe, and codec settings. Hardware encoder offload moves H.264 and H.265 compression to the available GPU encoder, keeping the compositor's frame pacing stable as destination count grows. Recordings are written through the same pipeline with their own format and bitrate profile, allowing master-quality program capture alongside bandwidth-tuned stream outputs.

Timing and synchronization are handled by an internal clock that aligns audio and video across sources with differing latency characteristics. Remote guest inputs, which arrive with network-induced buffering, can be offset against local camera sources to preserve lip sync on the program bus. Scene documents persist layer layouts, transition assignments, title template bindings, and output profiles as a single reproducible unit, so a validated show configuration can be reloaded verbatim on the same or a mirrored workstation.

## Compatibility

Wirecast Pro 16 is validated against 64-bit Windows 10 (21H2 and later) and Windows 11 (23H2 and later) on both physical workstations and virtualized production hosts. The application requires DirectX 11 capable graphics with at least 2 GB of VRAM; discrete adapters with 4 GB or more VRAM and a hardware encoder path (NVENC, QSV, or AMF) are recommended for multi-camera scenes and simultaneous ISO recording. A minimum of 8 GB RAM is sufficient for single-destination 1080p workflows, while 16 GB or more is advised when ISO recording runs alongside multi-destination output. Storage provisioning should account for both the 20 GB application footprint and sustained write throughput for program and per-source captures; NVMe volumes are recommended for anything beyond short sessions.

Capture hardware compatibility follows standard USB 3.0 and PCIe capture device conventions, and 25 Mbps of upload bandwidth per 1080p destination is the baseline for stable streaming. NDI input and output operate over the local network and require mDNS discovery to remain unobstructed between the Wirecast host and sender machines. Virtual camera output is exposed to any application that consumes a DirectShow-compatible capture source, and Rendezvous guest ingest requires wired connectivity on both ends to keep guest audio buffers within acceptable latency bounds.

The Pro tier's simultaneous multi-destination streaming, ISO recording, remote guest capacity, and advanced title templates are all available on the supported Windows builds without additional runtime dependencies beyond what the installer provisions. Hardware encoder session limits per adapter should be factored into deployment planning when additional encoders share the same GPU. Documents, scene presets, and title templates authored on one supported workstation load on another provided capture device names and NDI sender labels resolve consistently across hosts.

## FAQ

### Does Wirecast Pro 16 support concurrent GPU encoder sessions when streaming to multiple destinations?

Encoder session limits are governed by the installed adapter and driver, not by the application. NVENC and QSV expose a finite pool of concurrent sessions per GPU, and each active destination plus per-source ISO hardware encode consumes one slot. When the pool is exhausted, route ISO recordings to x264 or distribute destinations across a second adapter. Verify the configured encoder path per destination in the encoder profile before going live.

### How is audio/video synchronization maintained between local camera inputs and remote guests?

Local capture sources and network-delivered guests traverse different buffering paths, so Wirecast Pro 16 exposes per-source audio offset controls rather than enforcing a global sync value. Apply a compensating delay on local camera audio to align with guest audio, and reduce the guest buffer to its lowest stable setting. Confirm both endpoints are wired and that guest send bitrate falls within the expected range before finalizing offsets.

### Can scene documents be shared between production workstations with different capture hardware?

Yes, but device references resolve by name at load time. Keep the `.wirecast` document and its referenced title templates and scoreboard sources in a versioned shared location, and standardize capture device labels and NDI sender names across hosts. Any source whose name does not match at load time falls back to an unavailable placeholder and must be re-bound manually.

### What determines keyframe alignment when the program bus feeds several destinations simultaneously?

Each destination derives its GOP from its own encoder profile, so intervals are not synchronized globally. Platforms requiring a fixed keyframe interval must have it set explicitly per destination rather than inherited from the shared default. When destinations demand mismatched GOPs, isolate them in separate encoder profiles to prevent one target from forcing re-encoding on another.

### How should recording format be chosen for productions that may end abruptly?

Container choice affects recoverability. MP4 leaves an unbounded file if the process terminates mid-write, whereas MKV and MXF tolerate abrupt termination more reliably. For unattended or rack deployments, prefer MKV or MXF for the program recording, enable per-source ISO recording so individual files survive a corrupted program container, and write to a dedicated NVMe volume separate from the OS drive to reduce write contention.

### Does Wirecast Pro 16 expose the program and preview feeds to other local applications?

Yes. Virtual camera and NDI output publish the program bus, and NDI additionally exposes the preview feed, to other applications on the same host or LAN. Enable the desired output in Preferences and confirm the consuming application selects the correct sender. On segmented networks, verify mDNS discovery is not blocked between the Wirecast host and the receiving machine.

### What is the recommended approach for diagnosing encoder initialization failures at startup?

Launch with verbose logging for a single run to capture encoder negotiation details, then inspect the session log in the per-user logs directory. Confirm the preferred hardware encoder is pinned explicitly rather than left on Auto, since Auto can mis-detect the adapter under multi-GPU configurations. A non-zero exit code at launch indicates encoder initialization failure and should be correlated against the log timestamp.

## Disclaimer

Wirecast Pro 16 is a professional live production tool intended for legitimate broadcast, recording, and streaming workflows. It is distributed as a licensed desktop application for Windows 10 and Windows 11, and its use is governed by the accompanying license agreement. The application is provided on an "as is" basis, without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement.

Operators are solely responsible for ensuring that their use of Wirecast Pro 16 complies with all applicable laws, regulations, and third-party platform terms of service, including those governing streaming destinations, remote guest participation, and content distribution. Compositing, recording, and multi-destination output behavior depends on hardware configuration, encoder availability, network conditions, and capture device drivers; results may vary across workstations. Always validate a production configuration in a controlled rehearsal before relying on it for a live broadcast.

Wirecast Pro 16 does not include, bundle, or endorse any third-party utility that alters, circumvents, or bypasses licensing, authentication, or access controls. Any such modification is unsupported, may compromise system integrity, and voids eligibility for technical support. Users seeking additional capability should consult the official feature set and licensing tiers rather than applying unauthorized changes to the installed application.

The developers and maintainers of this reference documentation accept no liability for direct, indirect, incidental, consequential, or special damages arising from the installation, configuration, or operation of Wirecast Pro 16, including but not limited to lost recordings, interrupted streams, data corruption, or missed broadcast windows. Production environments should maintain independent backups, redundant recording paths, and documented recovery procedures.

## License

Wirecast Pro 16 is distributed under the MIT License, a permissive licensing model that grants unrestricted use, modification, and redistribution of the software for both personal and commercial purposes. The license imposes minimal obligations on downstream users, requiring only preservation of the original copyright notice and license text in all copies or substantial portions of the software. This structure supports integration into proprietary production pipelines, internal tooling, and redistributed builds without imposing copyleft constraints on derivative works.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use. Operators deploying Wirecast Pro 16 in live production environments should validate behavior against their own acceptance criteria before committing to air.

Redistribution in source or binary form is permitted provided the copyright notice, the list of conditions, and the disclaimer are retained. Modified versions may be distributed under the same terms; sublicensing under a different license is permitted as long as the original notice accompanies the redistributed component. Attribution within documentation or about screens is appreciated but not required beyond the notice retention described above.

Contributions submitted to the project are accepted under the same MIT terms unless explicitly stated otherwise at submission time. Users seeking to redistribute Wirecast Pro 16 as part of a commercial bundle should retain the license text verbatim in the distributed package and confirm that no additional restrictions are imposed on recipients beyond those enumerated in the license.