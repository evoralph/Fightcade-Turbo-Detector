# FIGHTCADE / TURBO DETECTOR

### EVORALPH

[![Latest Release](https://img.shields.io/github/v/release/evoralph/Fightcade-Turbo-Detector?style=for-the-badge&color=success)](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/evoralph/Fightcade-Turbo-Detector/total?style=for-the-badge&color=blue)](https://github.com/evoralph/Fightcade-Turbo-Detector/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=for-the-badge&logo=windows)
[![License](https://img.shields.io/badge/License-Proprietary-gray?style=for-the-badge)](LICENSE.md)

<p align="center">
  <a href="https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest"><b>Download</b></a> |
  <a href="#screenshots">Screenshots</a> |
  <a href="#features">Features</a> |
  <a href="CHANGELOG.md">Changelog</a> |
  <a href="ROADMAP.md">Roadmap</a> |
  <a href="https://github.com/evoralph/Fightcade-Turbo-Detector/discussions">Discussions</a> |
  <a href="https://github.com/evoralph/Fightcade-Turbo-Detector/issues/new/choose">Support</a> |
  <a href="SECURITY.md">Security</a> |
  <a href="LICENSE.md">License</a>
</p>

---

**Advanced replay input analysis for the Fightcade community.**

Fightcade Turbo Detector is a standalone Windows application designed to analyze replay inputs, visualize frame-level directional and button activity, and identify potentially automated input patterns.

Built for competitive fighting-game players, tournament organizers, replay analysts, and community members interested in understanding player input behavior.

The application provides detailed, measurable input statistics to support responsible investigation and analysis.

---

## Download

[![Download Latest Version](https://img.shields.io/badge/DOWNLOAD-LATEST%20VERSION-2EA44F?style=for-the-badge&logo=github)](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest)

**Standalone Windows executable | No installation | No Python required**

- [Latest Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest)
- [All Releases](https://github.com/evoralph/Fightcade-Turbo-Detector/releases)
- [Version History and Changelog](CHANGELOG.md)

Download the executable directly from the official GitHub Releases page.

---

## Release Update: v3.3.0

**Street Fighter II & III — Multi-Game Update**

**[Download v3.3.0](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.3.0)**

- Expanded FBNeo decoder profiles across the Street Fighter II and III arcade families.
- Automatically identifies the game and input record layout from the replay URL.
- Updated EVORALPH visual identity, executable icon and HTML report styling.
- Replay duration is calculated automatically from captured frames; cached captures and available public listing metadata can provide a length earlier.
- Retains Turbo, SOCD, Macro, Directional Pattern and High-Speed analysis, plus the input visualizer.

See the [Changelog](CHANGELOG.md) for validation details and limitations.

---

## Screenshots

The screenshots below illustrate an earlier interface. Version 3.3.0 uses the updated EVORALPH branding.

### Main Interface

Analyze replay inputs, compare player statistics, and investigate frame-level button timing.

![Main Interface](main-interface.png)

### Multi-Button Analysis

Visualize all six attack buttons simultaneously, examine combined input activity, and investigate high-speed input events.

![Multi-Button Analysis](multi-button-analysis.png)

### Replay Cache

Access locally saved replay data without downloading the same replay again.

![Replay Cache](replay-cache-v2.png)

---

## Features

### Replay Analysis

- Direct Fightcade replay downloading
- Automatic game identification and replay duration calculation
- Automatic replay input decoding
- Individual player input statistics
- Individual button CPS statistics
- Peak clicks-per-second measurements
- Frame-by-frame input visualization
- One-frame and two-frame hold analysis
- Automatic turbo candidate detection
- Adjustable detection thresholds
- Interactive peak CPS inspection
- Reanalysis of previously downloaded replays

### Advanced Input Analysis

- Six-button simultaneous input timelines
- Combined CPS measurements
- High-speed input event detection
- Simultaneous button press analysis
- Press, hold, and release duration statistics
- Input timing consistency analysis
- Candidate burst timing visualization
- Frame-level input inspection

### Joystick & SOCD Analysis

- Eight-way screen-relative directions, neutral and all opposing-direction combinations
- Simultaneous Left + Right, Up + Down and both-axis event detection
- Directional and attack-button timelines with frame inspection
- Cardinal and exact-state hold statistics, direction transitions and onset intervals
- Adjustable SOCD timing clusters and direction-only repeated sequences

### Macro Candidate Analysis

- Exact repeated input-state sequences, including direction and attack combinations
- Configurable minimum matches, transitions and maximum sequence length
- Matching occurrence timelines and sortable candidate table
- Macro/SOCD overlap and all-three-punch correlation
- Animated top-down joystick and six-button visualizer with play, pause, step, loop and speed controls
- One reusable visualizer window across occurrences
- Automatic high-speed, SOCD and macro candidate counts on the main screen

### Replay Management

- Recent replay history
- Persistent local replay cache
- Replay cache management
- Saved replay reanalysis
- Replay folder access

### Reporting

- HTML analysis report generation
- Detailed player input statistics
- Candidate burst reporting
- Replay metadata and analysis summaries
- Application version, SOCD, directional statistics and completed macro/pattern scan results
- Independent whole-replay SOCD totals, linked event table and clearly labeled macro/SOCD overlap results

### Application

- EVORALPH dark interface
- Color-coded player statistics
- Persistent application settings
- Resizable application window
- Portable Windows executable
- No separate Python installation required

---

## Getting Started

1. Download the latest executable from the [Releases page](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest).
2. Launch Fightcade Turbo Detector.
3. Paste a Fightcade replay URL.
4. Click **Analyze URL**.
5. Review player statistics and detected candidate bursts.
6. Double-click a player statistics row to inspect peak CPS.
7. Open **Multi-Button Analysis** for advanced input investigation.
8. Open **SOCD / Directional Analysis** or **Macro Analysis** to investigate recorded opposing directions and repeated timing patterns.
9. Select a matching occurrence and play the input visualizer.
10. Generate an HTML report if desired.

Previously downloaded replays can be accessed through the replay cache without downloading the same replay again.

---

## Compatibility

| Requirement | Details |
| --- | --- |
| Operating System | Windows 10 / 11 |
| Installation | Portable executable |
| Python | Not required |
| Internet | Required for replay downloading |
| Supported families | Street Fighter II and Street Fighter III (FBNeo arcade) |
| Decoder profiles | 195 driver IDs, including regional revisions and variants |
| Input Analysis | Six attack buttons and four cardinal directions |
| Directional Input Analysis | Eight-way, neutral, SOCD, and exact-state patterns |
| Report Format | HTML |
| Distribution | Official GitHub Releases |

### Tested game IDs

Initial replay compatibility checks were completed for `sf2`, `sf2ce`, `sf2hf`, `ssf2`, `ssf2xjr1`, `ssf2tnl`, `hsf2`, `sfiii`, `sfiii2` and `sfiii3nr1`. Other decoder profiles are source-derived and not individually live-tested. Physical input mapping and replay completeness have not been independently verified. Other game families and emulator formats are not supported.

Replay lengths use nominal 60 fps. For an uncached replay, public listing metadata may be unavailable; the application calculates the captured length during download. A pre-download total or ETA is not guaranteed. No browser extension or login is required.

---

## Understanding the Results

Fightcade Turbo Detector examines recorded button and directional inputs for unusually fast, repetitive, or consistent timing patterns.

### Analysis Terminology

| Measurement | Description |
| --- | --- |
| CPS | Number of button presses per second |
| Peak CPS | Highest measured button press frequency |
| Hold Duration | Number of consecutive frames a button remains pressed |
| Release Duration | Number of frames between a release and subsequent press |
| Interval Consistency | Regularity of timing between button presses |
| Hold Consistency | Regularity of button hold durations |
| Combined CPS | Total button presses across all six attack buttons |
| Candidate Burst | A sequence of inputs meeting configured detection criteria |
| SOCD | Simultaneous opposing cardinal directions recorded in the replay |
| Macro Candidate Group | A group of non-overlapping occurrences of an exact repeated input sequence |
| Directional notation | Screen-relative numpad notation (5 = neutral) |

### Default Detection Settings

| Setting | Default |
| --- | --- |
| Minimum CPS | 12 |
| Minimum Presses | 8 |
| Hold Consistency | 80% |

Detection thresholds can be adjusted within the application.

These settings are investigative criteria, not universal definitions of cheating or automated input behavior.

### Interpreting Candidate Results

A detected candidate indicates that a sequence of recorded inputs meets the configured detection criteria.

It does not automatically establish that a player used turbo, macros, or other forms of input automation.

Results should be evaluated alongside gameplay context, input timing, repeated patterns, and other available evidence.

Macro scans match exact timing, with the final input state matched at onset. Different candidate groups may overlap. Normal trained play can produce exact repeats. The defaults require 3 non-overlapping matches, 7–14 transitions and 8–180 frames; direction-only sequences and short periodic loops are excluded by default. The visualizer represents decoded inputs, not physical controller movements.

SOCD cleaning may remove simultaneous physical presses before the replay is recorded. Recorded SOCD does not demonstrate a particular controller, cleaning mode or rule violation; zero SOCD events does not establish that opposing directions were never physically pressed. Timing assumes 60 fps.

---

## Development Roadmap

Fightcade Turbo Detector is intended to evolve into a more comprehensive fighting-game input analysis platform.

### Upcoming Development Priorities

Planned work remains subject to testing and replay-data availability:

- Special move motion recognition and charge timing
- More controlled testing of low-speed, variable-speed and exact repeated input patterns
- Advanced macro screening, including near-match and mirrored-motion comparisons
- Improved replay decoding reliability and reduced potential false positives
- Batch replay analysis, cross-replay comparisons and additional game compatibility
- CSV and JSON exports, anonymous reporting and update notifications

**[View the Complete Development Roadmap](ROADMAP.md)**

---

## Version History

Application updates, new features, improvements, bug fixes, and known limitations are documented in the project changelog.

- [View the Changelog](CHANGELOG.md)
- [View the Latest Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest)
- [Browse Previous Releases](https://github.com/evoralph/Fightcade-Turbo-Detector/releases)

---

## Security & File Verification

Fightcade Turbo Detector is distributed as a standalone Windows executable through the official GitHub repository.

### Download Safety

- Download the application only from official GitHub Releases.
- Avoid unofficial mirrors or redistributed executables.
- Verify the SHA-256 checksum against the official release notes when provided.

### SHA-256 Verification

To calculate the SHA-256 checksum of the downloaded executable, open Windows PowerShell and run:

```powershell
Get-FileHash "C:\Path\To\Downloaded\File.exe" -Algorithm SHA256
```

Replace the example path with the actual location of the downloaded executable.

Compare the resulting hash with the SHA-256 checksum published in the corresponding release notes.

### Windows SmartScreen

Windows SmartScreen may display a warning because the executable is unsigned.

An unsigned executable should not automatically be considered safe or unsafe. Always verify the download source and file integrity before running unfamiliar software.

### Security Vulnerabilities

Please report potential security vulnerabilities privately rather than creating a public issue.

- [Security Policy](SECURITY.md)
- [Privately Report a Vulnerability](https://github.com/evoralph/Fightcade-Turbo-Detector/security/advisories/new)

---

## Community & Support

Community feedback is welcome and helps determine future development priorities.

| Resource | Purpose |
| --- | --- |
| [Community Discussions](https://github.com/evoralph/Fightcade-Turbo-Detector/discussions) | General discussion, questions, and feedback |
| [Report a Bug](https://github.com/evoralph/Fightcade-Turbo-Detector/issues/new/choose) | Report application problems |
| [Request a Feature](https://github.com/evoralph/Fightcade-Turbo-Detector/issues/new/choose) | Suggest new functionality |
| [Development Roadmap](ROADMAP.md) | View planned and proposed features |
| [Changelog](CHANGELOG.md) | Review application updates |
| [Code of Conduct](CODE_OF_CONDUCT.md) | Community participation guidelines |
| [Security Policy](SECURITY.md) | Security and vulnerability reporting |

When reporting a bug, please include:

- Application version
- Windows version
- Description of the issue
- Steps to reproduce the issue
- Relevant replay URL, when appropriate
- Screenshots or error messages, if available

Please avoid publicly sharing sensitive personal information.

---

## Development Philosophy

The primary development priorities are:

- Accuracy
- Reliability
- Transparency
- Reproducibility
- Ease of use
- Responsible interpretation of results
- Fair competitive play

Fightcade Turbo Detector is designed to provide measurable input data and investigative tools rather than automatically determine whether a player is cheating.

The objective is to help the community better understand recorded fighting-game input behavior.

---

## Important Disclaimer

Detected input patterns do not constitute definitive proof of cheating, turbo usage, macros, or other automated inputs.

High CPS measurements, consistent input timing, repeated sequences, and frame-perfect inputs should always be evaluated within the appropriate gameplay context.

Replay decoding and input analysis may have limitations.

The application analyzes recorded replay data and does not directly inspect a player's physical controller or input hardware.

Users are responsible for interpreting and using analysis results appropriately.

This is an unofficial community project and is not affiliated with, endorsed by, or sponsored by Fightcade or Capcom.

---

## License

Fightcade Turbo Detector is distributed as closed-source proprietary software.

All rights are reserved for original project components.

Third-party components remain subject to their respective licenses.

Use and distribution of the application are subject to the terms described in the project license.

**[Read the Full Software License](LICENSE.md)**

---

<p align="center">
  <b>FIGHTCADE / TURBO DETECTOR</b>
</p>

<p align="center">
  <b>DEVELOPED BY EVORALPH</b>
</p>

<p align="center">
  <i>Built for the fighting game community.</i>
</p>

<p align="center">
  <a href="https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest">Download</a> |
  <a href="https://github.com/evoralph/Fightcade-Turbo-Detector/discussions">Community</a> |
  <a href="ROADMAP.md">Roadmap</a>
</p>

