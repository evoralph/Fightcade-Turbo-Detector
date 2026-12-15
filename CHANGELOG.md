# Changelog

**FIGHTCADE / TURBO DETECTOR**

**VIBECODED BY EVORALPH**

All notable changes to Fightcade Turbo Detector will be
documented in this file.

## [Unreleased]

Future features, improvements, and fixes will be documented
here as development progresses.

## [3.1.0] - 2026-12-14

### First Official Public Release

#### Replay Analysis

- Direct Fightcade replay downloading.
- Automatic replay input decoding.
- Individual player and button statistics.
- Peak clicks-per-second (CPS) measurements.
- Frame-by-frame input visualization.
- One-frame and two-frame hold statistics.
- Automatic turbo candidate detection.
- Adjustable detection thresholds.
- Reanalysis of previously downloaded replay data.

#### Advanced Input Analysis

- Six-button simultaneous input timelines.
- Combined CPS measurements.
- High-speed input event detection.
- Simultaneous button press analysis.
- Press, hold, and release duration statistics.
- Input timing consistency analysis.
- Interactive peak CPS inspection.
- Candidate burst timing visualization.

#### Replay Management

- Persistent local replay cache.
- Recent replay history.
- Saved replay analysis.
- Replay folder access.
- Download progress indicators.
- Partial replay analysis.
- Replay chat extraction.

#### Reporting

- HTML analysis report generation.
- Detailed player input statistics.
- Candidate burst reporting.
- Replay metadata and analysis summaries.

#### User Interface

- Fightcade-inspired dark theme.
- Color-coded player statistics.
- Interactive frame-level timelines.
- Persistent application settings.
- Custom application icon.
- Resizable application window.
- Standalone Windows executable.
- No separate Python installation required.

#### Default Detection Settings

| Setting | Default |
| --- | --- |
| Minimum CPS | 12 |
| Minimum Presses | 8 |
| Hold Consistency | 80% |

#### Known Limitations

- Primarily developed and tested with Super Street
  Fighter II Turbo (ssf2xjr1).
- Other Fightcade games have not been extensively tested.
- Replay chat extraction may be incomplete.
- Replay completeness and auxiliary packet handling
  have not been independently verified.
- Timing calculations assume 60 frames per second.
- Windows SmartScreen may display a warning because
  the executable is unsigned.
- Detected input patterns are not definitive proof
  of cheating or automated inputs.

## Version Numbering

The project uses the following version format:

MAJOR.MINOR.PATCH

- MAJOR: Significant application or architectural changes.
- MINOR: New features and substantial improvements.
- PATCH: Bug fixes and minor refinements.

## Release History

[Latest Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest)

[All Releases](https://github.com/evoralph/Fightcade-Turbo-Detector/releases)

[3.1.0]: https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.1.0

---

**DEVELOPED BY EVORALPH**

**VIBECODED BY EVORALPH**

*Built for the fighting game community.*
