# Development Roadmap

**FIGHTCADE / TURBO DETECTOR**

**VIBECODED BY EVORALPH**

## Project Status

| Version | Status | Development Focus |
| --- | --- | --- |
| v3.1.0 | Released | Initial public release |
| v3.1.1 | Latest Release | Branding and maintenance update |
| v3.2.0 | Next Planned Release | Joystick and directional input analysis |
| v3.3.0 | Proposed | Special move recognition and charge analysis |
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

- [x] Replay chat extraction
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

## v3.2.0 - Joystick & Directional Input Analysis

**Status: Next Planned Feature Release**

The primary objective of v3.2.0 is to expand replay
analysis beyond the six attack buttons by introducing
frame-level joystick and directional input analysis.

### Phase 1: Directional Input Decoding

- [ ] Identify directional input bit mappings
- [ ] Decode Up, Down, Left, and Right inputs
- [ ] Decode diagonal directional inputs
- [ ] Detect neutral directional states
- [ ] Validate directional inputs against known gameplay sequences
- [ ] Verify directional input decoding for both players
- [ ] Verify compatibility with previously cached replay data
- [ ] Investigate unsupported or contradictory directional states

### Phase 2: Directional Input Visualization

- [ ] Eight-way directional input visualization
- [ ] Frame-by-frame directional input history
- [ ] Dedicated directional input timeline
- [ ] Visual directional input indicators
- [ ] Neutral position visualization
- [ ] Traditional fighting-game numpad notation
- [ ] Directional arrow notation
- [ ] Player-specific directional input inspection

### Planned Directional Input Notation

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

Directional notation will initially represent absolute
recorded directions.

Character-facing-relative notation may be considered
later if reliable facing information is available.

### Phase 3: Directional Input Statistics

- [ ] Individual directional input counts
- [ ] Directional input frequency statistics
- [ ] Directional hold duration statistics
- [ ] Directional release duration statistics
- [ ] Directional transition timing analysis
- [ ] Neutral duration statistics
- [ ] Directional input timing consistency
- [ ] Peak directional input frequency
- [ ] Directional input distribution statistics

### Phase 4: Combined Input Analysis

- [ ] Combined joystick and attack button timelines
- [ ] Simultaneous directional and attack input visualization
- [ ] Directional and attack input synchronization
- [ ] Combined frame-level input inspection
- [ ] Directional input inspection during candidate bursts
- [ ] Directional input inspection during high-speed events
- [ ] Improved timeline navigation and zoom controls

### Phase 5: Reporting Improvements

- [ ] Include application version in exported HTML reports
- [ ] Include directional input statistics in HTML reports
- [ ] Include directional input analysis summaries
- [ ] Improve report readability
- [ ] Investigate anonymous report exporting

### Phase 6: Validation and Release Testing

- [ ] Controlled directional input testing
- [ ] Validate all eight directions and neutral
- [ ] Validate simultaneous directional and attack inputs
- [ ] Compare decoded inputs against known gameplay sequences
- [ ] Verify existing button statistics remain unchanged
- [ ] Verify existing turbo candidate detection remains unchanged
- [ ] Test previously cached replays
- [ ] Test newly downloaded replays
- [ ] Test large replay processing
- [ ] Test HTML report generation
- [ ] Test application performance and stability
- [ ] Update application documentation
- [ ] Update GitHub screenshots
- [ ] Build standalone Windows executable
- [ ] Generate SHA-256 checksum
- [ ] Publish official v3.2.0 release

Directional input decoding must be validated before
advanced motion recognition or directional automation
detection is introduced.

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
- [ ] Improve chat extraction accuracy
- [ ] Improve chat sender identification
- [ ] Add automatic update notifications
- [ ] Improve error reporting and diagnostics
- [ ] Add anonymous report exporting
- [ ] Improve timeline navigation and zoom controls

---

## v3.3.0 - Proposed Advanced Directional Analysis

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
- [ ] Simultaneous opposing cardinal direction (SOCD) analysis, where supported by replay data

Recorded replay inputs may not preserve every physical
controller input or pre-processing directional state.

Motion recognition will depend on validated directional
decoding and applicable game-specific input rules.

---

## v3.4.0 - Proposed Advanced Macro Analysis

- [ ] Potential macro input pattern detection
- [ ] Repeated multi-button sequence recognition
- [ ] Repeated joystick sequence recognition
- [ ] Combined joystick and button sequence recognition
- [ ] Frame-perfect input repetition analysis
- [ ] Input sequence timing comparisons
- [ ] Repeated special move execution comparisons
- [ ] Statistical input consistency analysis
- [ ] Configurable macro candidate detection thresholds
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

**VIBECODED BY EVORALPH**

*Built for the fighting game community.*
