# Development Roadmap

**FIGHTCADE / TURBO DETECTOR**

## Project Status

| Version | Status | Development Focus |
| --- | --- | --- |
| v3.1.0 | Released | Initial public release |
| v3.1.1 | Released | Branding and maintenance update |
| v3.2.0 | Released | Joystick, SOCD and macro candidate analysis |
| v3.2.1 | Released | Maintenance update |
| v3.3.0 | Latest Release | SFII/SFIII multi-game support and EVORALPH branding |
| Future | Proposed | Special move recognition and charge analysis |
| v3.4.0 | Proposed | Advanced macro candidate detection |
| v3.5.0 | Proposed | Expanded replay and player analysis |
| v4.0.0 | Long-Term Goal | Comprehensive fighting-game input analysis platform |

[Download the Latest Public Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest)

---

## v3.1.0 - Completed Features

### Replay and Input Analysis

- [x] Direct Fightcade replay downloading
- [x] Automatic replay input decoding
- [x] Automatic turbo candidate detection
- [x] Individual button CPS statistics
- [x] Combined button CPS statistics
- [x] Frame-level input visualization
- [x] Multi-button input analysis
- [x] Simultaneous button press analysis
- [x] High-speed input event detection
- [x] Adjustable detection thresholds
- [x] Interactive peak CPS inspection
- [x] Press, hold, and release duration statistics
- [x] Input timing consistency analysis

### Replay Management and Reporting

- [x] Replay cache management
- [x] Recent replay history
- [x] Saved replay reanalysis
- [x] Partial replay analysis
- [x] HTML report generation
- [x] Persistent application settings
- [x] Standalone Windows executable
- [x] Official GitHub release

---

## v3.1.1 - Branding & Maintenance Update

**Status: Released**

**Release Date: December 15, 2026**

### Application Updates

- [x] EVORALPH application branding
- [x] Updated application version
- [x] Updated Help and About information
- [x] Updated HTML report branding
- [x] Updated Windows executable metadata
- [x] Updated executable build configuration
- [x] Preserved existing application functionality
- [x] Preserved existing detection algorithms
- [x] Preserved replay cache compatibility
- [x] Preserved application settings

### Validation and Distribution

- [x] Standalone executable compilation
- [x] Application startup testing
- [x] Replay analysis testing
- [x] Multi-button analysis testing
- [x] High-speed event scanning
- [x] HTML report export testing
- [x] Replay cache testing
- [x] Large replay processing test with 232,740 frames
- [x] SHA-256 checksum generation
- [x] GitHub release asset checksum verification
- [x] Updated repository documentation
- [x] Updated GitHub issue templates
- [x] Updated GitHub social preview banner
- [x] Updated application screenshots
- [x] Official v3.1.1 public release

This release focuses on branding and maintenance rather
than introducing new detection algorithms.

[View Official v3.1.1 Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.1.1)

---

## v3.2.0 - Joystick, SOCD & Macro Analysis

**Status: Released | 2026-12-16**

### Completed Features

- [x] Four-cardinal, eight-way, neutral and SOCD input decoding
- [x] Frame-level directional and attack-button timelines
- [x] Screen-relative numpad notation
- [x] SOCD event and player summaries
- [x] Directional frequency, hold and transition statistics
- [x] SOCD timing intervals and configurable clusters
- [x] Exact repeated-direction patterns
- [x] Exact repeated-input macro candidate groups and configurable thresholds
- [x] Matching occurrence timelines and sortable columns
- [x] Macro/SOCD correlation
- [x] Animated arcade joystick and six-button visualizer
- [x] Playback controls and single reusable visualizer window
- [x] Automatic high-speed, SOCD and macro counts
- [x] Application version and expanded analysis in HTML reports
- [x] Controlled directional/SOCD and synthetic macro testing
- [x] Final executable build, release verification and public documentation

Recorded opposing inputs and repeated timing patterns are investigative data,
not proof of cheating. Some physical inputs are cleaned before capture.

### Directional Input Notation

| Numpad | Direction | Symbol |
| --- | --- | --- |
| 7 | Up-Left | ↖ |
| 8 | Up | ↑ |
| 9 | Up-Right | ↗ |
| 4 | Left | ← |
| 5 | Neutral | • |
| 6 | Right | → |
| 1 | Down-Left | ↙ |
| 2 | Down | ↓ |
| 3 | Down-Right | ↘ |

Notation represents absolute screen directions. Character-facing-relative
notation remains a future possibility if reliable facing data is available.

[View Official v3.2.0 Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.2.0)

---

## v3.3.0 - Street Fighter II & III Multi-Game Update

**Status: Released | 2026-12-28**

- [x] FBNeo CPS1, CPS2 and CPS3 game profiles (195 driver IDs)
- [x] Automatic game identification and per-game input layout validation
- [x] Initial replay compatibility checks for ten core game IDs
- [x] Updated EVORALPH application branding and HTML reports
- [x] Automatic captured replay duration and cached duration lookup
- [x] Live captured-length and partial-capture indicators
- [x] 30 offline regression tests
- [ ] Individually validate remaining source-derived game profiles
- [ ] Independently verify input mapping and replay completeness
- [ ] Investigate reliable pre-download duration metadata for uncached replays

[View Official v3.3.0 Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/tag/v3.3.0)

---

## Ongoing Detection Improvements

- [ ] Improve replay decoding reliability
- [ ] Expand controlled turbo detection testing
- [ ] Improve detection of low-speed turbo patterns
- [ ] Improve detection of variable-speed turbo patterns
- [ ] Reduce potential false positives
- [ ] Improve repeated input pattern recognition
- [ ] Improve detection threshold customization
- [ ] Improve differentiation between manual and automated input patterns
- [ ] Evaluate detection performance using controlled test data

## Ongoing Application Improvements

- [ ] Improve replay download performance where possible
- [ ] Add automatic update notifications
- [ ] Improve error reporting and diagnostics
- [ ] Add anonymous report exporting
- [ ] Improve timeline navigation and zoom controls

---

## Future - Proposed Advanced Directional Analysis

- [ ] Special move motion recognition
- [ ] Quarter-circle forward and backward motion analysis
- [ ] Half-circle motion analysis
- [ ] Dragon punch motion analysis
- [ ] Full-circle and 720-degree motion analysis
- [ ] Charge duration and release timing analysis
- [ ] Repeated motion consistency analysis
- [ ] Special move input timing statistics
- [ ] Directional and attack input synchronization analysis
- [ ] Character-facing-relative directional notation, where supported
- [ ] Further SOCD behavior and directional/attack timing investigations, where supported by replay data

Recorded replay inputs may not preserve every physical
controller input or pre-processing directional state.

Motion recognition will depend on validated directional
decoding and applicable game-specific input rules.

---

## v3.4.0 - Proposed Advanced Macro Analysis

- [ ] Expand exact repeated-input screening to additional pattern types and near-matches
- [ ] Mirrored or character-facing-relative sequence comparisons, where supported
- [ ] Variable-timing multi-button and joystick sequence comparisons
- [ ] Input sequence timing comparisons
- [ ] Repeated special move execution comparisons
- [ ] Statistical input consistency analysis
- [ ] Expand and calibrate macro candidate detection thresholds
- [ ] Controlled macro detection validation
- [ ] False-positive evaluation

Repeated input patterns alone do not establish that a
player is using a macro or other automated input method.

---

## v3.5.0 - Proposed Replay & Player Analysis

- [ ] Additional Fightcade game support
- [ ] Batch replay downloading
- [ ] Batch replay analysis
- [ ] Historical player input statistics
- [ ] Side-by-side replay comparisons
- [ ] Cross-replay input pattern comparisons
- [ ] Player input consistency comparisons
- [ ] Round-by-round input analysis, where supported
- [ ] Custom replay analysis time ranges

---

## Future Features Under Consideration

### Visualization and Reporting

- [ ] Interactive CPS graphs
- [ ] Directional input frequency graphs
- [ ] Input timing distribution graphs
- [ ] Input duration histograms
- [ ] Directional input heatmaps
- [ ] Enhanced timeline navigation
- [ ] CSV analysis exports
- [ ] JSON analysis exports
- [ ] Customizable report formatting
- [ ] Anonymous player analysis reports
- [ ] Exportable input timeline images

### Application Customization

- [ ] Custom detection presets
- [ ] Game-specific detection profiles
- [ ] User-configurable analysis settings
- [ ] Optional light and dark themes
- [ ] Customizable player colors
- [ ] Configurable application layout
- [ ] Additional keyboard shortcuts

---

## v4.0.0 - Long-Term Vision

Develop Fightcade Turbo Detector into a comprehensive
fighting-game input analysis platform.

### Long-Term Goals

- Improve detection accuracy through controlled testing.
- Analyze both directional and attack inputs at the frame level.
- Improve recognition of potentially automated input patterns.
- Improve compatibility across supported fighting games.
- Improve replay analysis reliability and reproducibility.
- Maintain a lightweight, standalone Windows application.
- Maintain closed-source application distribution.
- Provide transparent and understandable analysis results.
- Support community-driven development priorities.
- Promote fair and responsible competitive play.

---

## Community Feedback

Community suggestions will help determine future
development priorities.

Users are encouraged to submit feature requests,
report bugs, and participate in development discussions.

- [Request a Feature](https://github.com/evoralph/Fightcade-Turbo-Detector/issues/new/choose)
- [Report a Bug](https://github.com/evoralph/Fightcade-Turbo-Detector/issues/new/choose)
- [Join Community Discussions](https://github.com/evoralph/Fightcade-Turbo-Detector/discussions)
- [View the Changelog](CHANGELOG.md)
- [Download the Latest Release](https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest)

---

## Development Philosophy

Accuracy, reliability, transparency, reproducibility,
and ease of use remain the primary development priorities.

Fightcade Turbo Detector is designed to help users
investigate and understand fighting-game input behavior
through detailed replay analysis.

The application is intended to provide measurable input
data, not to automatically determine whether a player
is cheating.

Unusual input patterns, high CPS measurements, repeated
sequences, and frame-perfect inputs do not independently
constitute definitive proof of cheating or automated inputs.

Analysis results should always be interpreted responsibly
and within the appropriate gameplay context.

New detection methods should be supported by controlled
testing before being presented as reliable investigative tools.

---

## Roadmap Disclaimer

This roadmap represents potential development goals.

Features, priorities, version assignments, and implementation
plans may change as development progresses.

Certain features may depend on the availability, accuracy,
and limitations of Fightcade replay data.

Proposed features are not currently available unless
explicitly documented in the corresponding release notes.

No specific release dates or feature commitments are guaranteed.

---

**DEVELOPED BY EVORALPH**

*Built for the fighting game community.*

