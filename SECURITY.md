# Security Policy

**FIGHTCADE / TURBO DETECTOR**

**VIBECODED BY EVORALPH**

## Supported Versions

Security fixes and maintenance are intended to focus on the latest public release.

| Version | Security Support |
| --- | --- |
| v3.1.0 (Current Release) | Supported |
| Earlier Development Versions | Not Supported |

Users are encouraged to download the latest available version.

## Official Downloads

Fightcade Turbo Detector is officially distributed through the GitHub Releases page:

https://github.com/evoralph/Fightcade-Turbo-Detector/releases/latest

Users should avoid downloading modified or redistributed executables from unverified third-party sources.

## File Integrity Verification

SHA-256 checksums are provided in release notes to allow users to verify the integrity of downloaded executables.

To calculate the SHA-256 checksum using Windows PowerShell:

```powershell
Get-FileHash .\Fightcade_Turbo_Detector_v3_1.exe -Algorithm SHA256
```

Compare the resulting hash with the checksum published in the corresponding release notes.

If the checksums do not match, do not execute the downloaded file.

## Windows SmartScreen

Fightcade Turbo Detector is currently distributed as an unsigned Windows executable.

Windows SmartScreen may display a warning because the application does not have an established publisher reputation or digital signature.

Users should independently verify the download source and file integrity before running the application.

A matching checksum verifies file integrity against the published checksum but does not independently guarantee software safety.

## Reporting a Vulnerability

Potential security vulnerabilities should be reported privately whenever possible.

Examples include:

- Unsafe handling of replay data.
- Malformed replay files causing unexpected behavior.
- Unauthorized access to local files.
- Exposure of sensitive information.
- Unexpected network activity.
- Executable tampering or unauthorized redistribution.

Please use GitHub's private vulnerability reporting feature when available.

Include the following information:

- Application version.
- Windows version.
- Description of the vulnerability.
- Steps to reproduce the issue.
- Potential security impact.
- Relevant supporting information.

Do not publicly disclose exploitable vulnerabilities or sensitive information before the maintainer has had an opportunity to investigate.

## Responsible Disclosure

Security researchers and community members are encouraged to report vulnerabilities responsibly.

Please avoid:

- Accessing data without authorization.
- Disrupting Fightcade services or infrastructure.
- Publishing sensitive player information.
- Distributing modified or malicious executables.
- Exploiting vulnerabilities against other users.

Reports will be reviewed as maintainer availability permits.

## Local Replay Data and Privacy

Fightcade Turbo Detector maintains a local replay cache to support replay analysis and reuse.

Cached files and exported reports may contain:

- Replay identifiers.
- Player names.
- Recorded gameplay inputs.
- Replay chat data.
- Replay metadata.
- Analysis results.

Users should review these files before sharing them publicly and remove identifying or sensitive information when appropriate.

## Security Limitations

Fightcade Turbo Detector is an independent community-developed application.

No guarantee is made that the application is free from vulnerabilities, software defects, or replay decoding limitations.

The application should not be considered an official anti-cheat enforcement system.

## Independence

Fightcade Turbo Detector is not affiliated with Fightcade or Capcom.

---

**DEVELOPED BY EVORALPH**

**VIBECODED BY EVORALPH**

*Built for the fighting game community.*
