# Changelog

**FIGHTCADE / TURBO DETECTOR**

All notable changes to Fightcade Turbo Detector will be
documented in this file.

## [3.3.0] - 2026-12-28

### Street Fighter II & III Multi-Game Update

- Added 195 FBNeo decoder profiles across CPS1, CPS2 and CPS3, including regional revisions and variants.
- Initial replay compatibility checks completed for ten core game IDs: `sf2`, `sf2ce`, `sf2hf`, `ssf2`, `ssf2xjr1`, `ssf2tnl`, `hsf2`, `sfiii`, `sfiii2` and `sfiii3nr1`.
- Automatic game identification from replay URLs, per-game record layout validation and improved auxiliary packet handling.
- Updated EVORALPH visual identity, Windows icon and branded HTML reports.
- Automatic replay duration calculation, cached capture lengths, optional public listing estimates and live captured-length display.
- Preserved existing Turbo, SOCD, Macro, Directional Pattern, High-Speed and input visualizer features.
- Preserved existing SSF2X replay-cache access; separate namespaces for other games. Updated version uses a separate settings file seeded from existing preferences.
- 30 offline regression tests passed; maintainer confirmed the final build works.

### Limitations

- Other profiles are source-derived; not all revisions have been individually live-tested.
- Replay completeness and physical input mapping are not independently verified. Timing uses nominal 60 fps.
- Fightcade listing metadata may be inaccessible. Uncached replay length is then calculated during capture; the total length and ETA are not available in advance.
- Detected patterns remain investigative candidates, not proof of cheating.

**[View Official v3.3.0 Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.3.0)**

---

## v3.2.1 | Maintenance Update

- General maintenance and interface refinements.
- In-game chat viewing and export are no longer available.

## [Unreleased]

Future improvements will be documented here. See [Development Roadmap](ROADMAP.md).

---

## [3.2.0] - 2026-12-16

### Joystick, SOCD & Macro Analysis

- Added frame-level four-cardinal, eight-way, neutral and opposing-direction input decoding.
- Added SOCD event detection for Left + Right, Up + Down and both axes, with player/type filters, exact frame ranges and durations.
- Added direction-state counts, frequency, hold statistics, combined directional and six-button timelines and screen-relative numpad notation.
- Added Directional Pattern Analyzer: cardinal holds, exact-state transitions, SOCD hold/onset histograms and adjustable timing clusters, direction-only repeats, and macro/SOCD correlation.
- Added exact repeated-input macro candidate analysis, configurable scan settings, matching occurrence lists and input timelines.
- Added animated, scalable top-down arcade input visualizer with visible joystick shaft, six buttons, press-onset effects, playback controls and a single reusable window.
- Added sortable macro candidate columns and retained selection during sorting.
- Added automatic high-speed, SOCD and macro candidate counts on the main screen, with cached completed results.
- Improved analysis window contrast, filters, tabs and navigation.
- Added application version and directional, SOCD, macro and directional pattern analysis to HTML reports.
- Clarified standalone SOCD totals versus macro/SOCD overlap in HTML reports, including quick navigation and explicit zero-match explanations.
- Retained existing turbo screening defaults (12 CPS, 8 presses, 80% hold consistency), replay cache and portable executable distribution.

### Validation

- Controlled opposing-direction replay: 3 events / 629 SOCD frames for the test player.
- Earlier internal revisions were checked against 269,040 decoded frames across four supplied replays; synthetic test cases also passed.
- Final Windows executable validation: Maintainer-supplied Windows x64 executable; executable format, version metadata and SHA-256 verified. HTML report changes passed synthetic regression checks.

### Known Limitations

- Developed for Super Street Fighter II Turbo (ssf2xjr1); other games have not been extensively tested.
- Replay completeness, auxiliary packets and chat extraction remain subject to limitations.
- Timing assumes 60 fps; directions are screen-relative, not character-facing-relative.
- Recorded opposing directions can be hidden by controller/emulator SOCD cleaning.
- Macro groups may overlap; exact-match analysis is not proof of macros or automation. It may miss variable timing, mirrored motions and patterns outside the selected bounds.
- The visualizer displays recorded input states, not the player's physical controller.
- Windows may show a SmartScreen warning because the executable is unsigned.

### Release Information

| Property | Details |
| --- | --- |
| Version | 3.2.0 |
| Release Date | 2026-12-16 |
| Platform | Windows 10 / 11 |
| Distribution | Portable executable |
| Filename | Fightcade_Turbo_Detector_v3_2_0.exe |
| File Size | 18.51 MiB (19,405,253 bytes) |
| SHA-256 | `72816F8191372E3AFF838355420AF92B00CDB1851BE44D890947D66D16A4A2E0` |

**[View Official v3.2.0 Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.2.0)**

---

## [3.1.1] - 2026-12-15

### Branding & Maintenance Update

#### Application Branding

- Updated developer branding to EVORALPH.
- Updated main application header.
- Updated application window titles.
- Updated Multi-Button Analysis window branding.
- Updated Help and About information.
- Updated HTML report branding.
- Preserved the existing application theme and icon.

#### Executable & Distribution

- Updated application version to 3.1.1.
- Updated Windows executable version metadata.
- Updated executable build configuration.
- Updated standalone executable filename.
- Updated project documentation and developer attribution.
- Updated GitHub issue templates.
- Updated GitHub social preview banner.
- Updated official application screenshots.
- Expanded the development roadmap.
- Maintained closed-source standalone distribution.
- Published official v3.1.1 GitHub release.

#### Compatibility & Stability

- Preserved existing replay analysis functionality.
- Preserved existing detection algorithms and thresholds.
- Preserved compatibility with previously cached replays.
- Preserved persistent application settings.
- Preserved HTML report generation.
- No intentional changes to input detection behavior.

#### Validation & Testing

- Successful standalone executable compilation.
- Successful application startup.
- Verified Windows executable version information.
- Verified main application branding.
- Tested replay analysis using a 23,280-frame replay.
- Tested six-button simultaneous input visualization.
- Tested combined CPS calculations.
- Tested high-speed input event scanning.
- Tested HTML report generation.
- Verified Help and About information.
- Tested Replay Cache Manager functionality.
- Successfully analyzed a cached 232,740-frame replay.
- Generated SHA-256 checksum for executable verification.
- Verified local executable checksum.
- Verified matching GitHub release asset checksum.

#### Release Information

| Property | Details |
| --- | --- |
| Version | 3.1.1 |
| Release Date | December 15, 2026 |
| Release Type | Branding and Maintenance |
| Platform | Windows 10 / 11 |
| Distribution | Standalone executable |
| Filename | Fightcade_Turbo_Detector_v3_1_1.exe |
| File Size | Approximately 10.9 MB |
| Installation | Not required |
| Python | Not required |

#### SHA-256 Checksum

`310C663957F6DC6CE7C7E0FCA5670011544E3A3272CC2012D43F0210D9F8B3F6`

The local executable checksum matches the checksum
generated by GitHub for the published release asset.

#### Release Notes

This is a maintenance and branding release.

No new detection algorithms or major analysis features
are introduced in this version.

Joystick and directional input analysis remain planned
for the upcoming v3.2.0 feature release.

Existing limitations from v3.1.0 remain applicable.

**[View Official v3.1.1 Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.1.1)**

---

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

- Primarily developed and tested with Super Street Fighter II Turbo (ssf2xjr1).
- Other Fightcade games have not been extensively tested.
- Replay chat extraction may be incomplete.
- Replay completeness and auxiliary packet handling have not been independently verified.
- Timing calculations assume 60 frames per second.
- Windows SmartScreen may display a warning because the executable is unsigned.
- Detected input patterns are not definitive proof of cheating or automated inputs.

**[View Official v3.1.0 Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.1.0)**

---

## Version Numbering

The project uses the following version format:

**MAJOR.MINOR.PATCH**

| Version Component | Description |
| --- | --- |
| MAJOR | Significant application or architectural changes. |
| MINOR | New features and substantial improvements. |
| PATCH | Bug fixes, maintenance updates, branding changes, and minor refinements. |

---

## Release History

| Version | Release Date | Description |
| --- | --- | --- |
| [v3.3.0](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.3.0) | 2026-12-28 | Street Fighter II & III Multi-Game Update |
| [v3.2.1](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.2.1) | See release | Maintenance Update |
| [v3.2.0](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.2.0) | 2026-12-16 | Joystick, SOCD & Macro Analysis |
| [v3.1.1](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.1.1) | 2026-12-15 | Branding & Maintenance Update |
| [v3.1.0](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.1.0) | 2026-12-14 | First Official Public Release |

- [Latest Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest)
- [All Releases](https://github.com/evoralph/Fightcade-Turbo-Detector/releases)
- [Development Roadmap](ROADMAP.md)

---

## Important Disclaimer

Detected input patterns do not constitute definitive
proof of cheating, turbo usage, macros, or other
automated inputs.

Analysis results should always be evaluated responsibly
and within the appropriate gameplay context.

Fightcade Turbo Detector is an unofficial community
project and is not affiliated with, endorsed by, or
sponsored by Fightcade or Capcom.

---

**DEVELOPED BY EVORALPH**

*Built for the fighting game community.*

