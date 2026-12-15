# FIGHTCADE / TURBO DETECTOR

### VIBECODED BY EVORALPH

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

Fightcade Turbo Detector is a standalone Windows application designed to analyze replay inputs, visualize frame-level button activity, and identify potentially automated input patterns.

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

## Release Update: v3.1.1

**Status: Pending publication.**

This maintenance release updates application and HTML report branding to EVORALPH, updates Windows executable version metadata, and preserves existing detection algorithms and thresholds.

Validation included replay analysis, six-button timelines, high-speed event scanning, HTML report export, and cached replay analysis of 232,740 frames. These smoke tests do not establish replay completeness or full regression coverage.

See the [Changelog](CHANGELOG.md) for details.

---

## Screenshots

Screenshots may show an earlier application version.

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

### Replay Management

- Recent replay history
- Persistent local replay cache
- Replay cache management
- Saved replay reanalysis
- Replay chat extraction
- Replay folder access

### Reporting

- HTML analysis report generation
- Detailed player input statistics
- Candidate burst reporting
- Replay metadata and analysis summaries

### Application

- Fightcade-inspired dark interface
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
8. Generate an HTML report if desired.

Previously downloaded replays can be accessed through the replay cache without downloading the same replay again.

---

## Compatibility

| Requirement | Details |
| --- | --- |
| Operating System | Windows 10 / 11 |
| Installation | Portable executable |
| Python | Not required |
| Internet | Required for replay downloading |
| Tested Game | Super Street Fighter II Turbo (ssf2xjr1) |
| Input Analysis | Six attack buttons |
| Directional Input Analysis | Planned for v3.2.0 |
| Report Format | HTML |
| Distribution | Official GitHub Releases |

Other Fightcade games have not been extensively tested.

Additional game compatibility is being considered for future development.

---

## Understanding the Results

Fightcade Turbo Detector examines recorded button inputs for unusually fast, repetitive, or consistent timing patterns.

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

---

## Development Roadmap

Fightcade Turbo Detector is intended to evolve into a more comprehensive fighting-game input analysis platform.

### Upcoming Development Priorities

**Target feature release: v3.2.0.** Scope and timing remain subject to development and testing.

#### Joystick and Directional Input Analysis

- Eight-way directional input decoding
- Neutral position detection
- Directional hold duration statistics
- Directional input frequency statistics
- Combined joystick and attack button timelines
- Frame-by-frame directional input history
- Traditional fighting-game input notation

#### Detection Improvements

- Improved replay decoding reliability
- Expanded controlled turbo detection testing
- Improved low-speed and variable-speed turbo detection
- Improved repeated input pattern recognition
- Reduction of potential false positives

### Future Features Under Consideration

- Special move motion recognition
- Quarter-circle and half-circle motion analysis
- Dragon punch motion analysis
- Charge duration and release timing analysis
- Potential macro input pattern detection
- Repeated input sequence comparisons
- Simultaneous opposing cardinal direction (SOCD) analysis
- Batch replay analysis
- Historical player input statistics
- Side-by-side replay comparisons
- Additional Fightcade game compatibility
- CSV and JSON analysis exports
- Application version identification in exported HTML reports
- Anonymous report exporting
- Automatic update notifications

These features are proposed development goals and are not currently available unless explicitly documented in the release notes.

Implementation may depend on the availability and limitations of Fightcade replay data.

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

Replay decoding, input analysis, and chat extraction may have limitations.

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
  <b>VIBECODED BY EVORALPH</b>
</p>

<p align="center">
  <i>Built for the fighting game community.</i>
</p>

<p align="center">
  <a href="https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest">Download</a> |
  <a href="https://github.com/evoralph/Fightcade-Turbo-Detector/discussions">Community</a> |
  <a href="ROADMAP.md">Roadmap</a>
</p>
