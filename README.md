# FIGHTCADE / TURBO DETECTOR

### VIBECODED BY RALPH

[![Latest Release](https://img.shields.io/github/v/release/evoralph/Fightcade-Turbo-Detector?style=for-the-badge&color=success)](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/evoralph/Fightcade-Turbo-Detector/total?style=for-the-badge&color=blue)](https://github.com/evoralph/Fightcade-Turbo-Detector/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=for-the-badge&logo=windows)
![License](https://img.shields.io/badge/License-Proprietary-gray?style=for-the-badge)

Advanced replay input analysis for the Fightcade community.

Fightcade Turbo Detector is a standalone Windows application designed to analyze replay inputs, visualize frame-level button activity, and identify potentially automated input patterns.

---

## Download

[![Download Latest Version](https://img.shields.io/badge/DOWNLOAD-LATEST%20VERSION-2EA44F?style=for-the-badge&logo=github)](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest)

**Standalone Windows executable | No installation | No Python required**


---

## Screenshots

### Main Interface

Analyze replay inputs, compare player statistics, and investigate frame-level button timing.

![Main Interface](main-interface.png)

### Multi-Button Analysis

Visualize all six attack buttons simultaneously and investigate high-speed input events.

![Multi-Button Analysis](multi-button-analysis.png)

### Replay Cache

Access locally saved replay data without downloading the same replay again.

![Replay Cache](replay-cache-v2.png)

---

## Features

### Replay Analysis

- Direct Fightcade replay downloading
- Individual button CPS statistics
- Frame-by-frame input visualization
- One-frame and two-frame hold analysis
- Automatic turbo candidate detection
- Adjustable detection thresholds

### Advanced Input Analysis

- Six-button simultaneous input timelines
- Combined CPS measurements
- High-speed event detection
- Simultaneous button press analysis
- Press, hold, and release duration statistics
- Input timing consistency analysis

### Additional Tools

- Replay chat extraction
- Recent replay history
- Replay cache management
- HTML report generation
- Persistent application settings

---

## Getting Started

1. Download the latest executable from the Releases page.
2. Launch Fightcade Turbo Detector.
3. Paste a Fightcade replay URL.
4. Click **Analyze URL**.
5. Review player statistics and detected candidate bursts.
6. Double-click a player statistics row to inspect peak CPS.
7. Open Multi-button Analysis for advanced input investigation.

## Compatibility

| Requirement | Details |
|---|---|
| Operating System | Windows 10 / 11 |
| Installation | Portable executable |
| Python | Not required |
| Internet | Required for replay downloading |
| Tested Game | Super Street Fighter II Turbo (ssf2xjr1) |

Other Fightcade games have not been extensively tested.

## Understanding the Results

Fightcade Turbo Detector examines recorded button inputs for unusually fast or repetitive timing patterns.

Detection statistics include:

- **CPS:** Button presses per second.
- **Hold Duration:** Number of consecutive frames a button remains pressed.
- **Interval Consistency:** Regularity of timing between button presses.
- **Hold Consistency:** Regularity of button hold durations.
- **Combined CPS:** Total button presses across all six attack buttons.

These measurements provide investigative information, not automatic conclusions about player behavior.

## Security & File Verification

The application is distributed as a standalone Windows executable.

SHA-256 checksums are provided in the release notes to help users verify downloaded files.

Windows SmartScreen may display a warning because the executable is unsigned.

## Feedback & Support

Found a bug or have a feature suggestion?

[Submit an Issue](https://github.com/evoralph/Fightcade-Turbo-Detector/issues)

Please include the application version, a description of the issue, and the relevant replay URL when appropriate.

## Important Disclaimer

Detected input patterns do not constitute definitive proof of cheating or automated inputs. Results should always be evaluated in context.

Replay decoding and chat extraction may have limitations.

This is an unofficial community project and is not affiliated with Fightcade or Capcom.

## License

Closed-source proprietary software. All rights reserved for original project components. Third-party components remain subject to their respective licenses.

---

**DEVELOPED BY RALPH**

**VIBECODED BY RALPH**

Built for the fighting game community.
