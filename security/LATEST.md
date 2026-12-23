# EasyReq v0.1.0 — Security Report

Security and integrity checks performed automatically during this release build.

## Build Integrity

- **Build system:** GitHub Actions
- **Release tag:** `v0.1.0`
- **Release date:** 2026-12-23

## Antivirus Scanning

| Platform | File | Microsoft Defender | ClamAV | Manual VirusTotal Check |
| :--- | :--- | :--- | :--- | :--- |
| Windows (x64) | `EasyReq_0.1.0_setup.exe` | PASSED | PASSED | [Check hash](https://www.virustotal.com/gui/file/4525e76cb488363a2bba50f3414d9b079c255337b6da8500f5c97472d6fc6e87) |
| macOS (Apple Silicon) | `EasyReq_0.1.0_aarch64.dmg` | N/A | PASSED | [Check hash](https://www.virustotal.com/gui/file/328021daa8335b78d9f05a30d63e3831506c45ea9a8c957b82f51363c873c4d1) |
| Linux (deb) | `EasyReq_0.1.0_amd64.deb` | N/A | PASSED | [Check hash](https://www.virustotal.com/gui/file/0d6d109d3c172aff3ce0e99742ddd167349710bf67f66ae709d1d4b1cbe5cc7d) |

> VirusTotal links open the hash lookup page directly. You can also upload a file manually at [VirusTotal Upload](https://www.virustotal.com/gui/home/upload).

## File Integrity (SHA-256)

```text
328021daa8335b78d9f05a30d63e3831506c45ea9a8c957b82f51363c873c4d1  ./EasyReq_0.1.0_aarch64.dmg
0d6d109d3c172aff3ce0e99742ddd167349710bf67f66ae709d1d4b1cbe5cc7d  ./EasyReq_0.1.0_amd64.deb
4525e76cb488363a2bba50f3414d9b079c255337b6da8500f5c97472d6fc6e87  ./EasyReq_0.1.0_setup.exe
```

## Important

Antivirus scans and checksums provide additional verification but do not guarantee that software is malware-free.

---

## Microsoft Defender Log

```text
# Microsoft Defender Scan Report

- File: EasyReq_0.1.0_setup.exe
- Scanner: Microsoft Defender Antivirus
- Scan date (UTC): 2026-12-23 11:28:26
- Result: PASSED
- Detections: 0
```

## ClamAV Log

```text
# ClamAV Scan Summary

- Scanner: ClamAV 1.5.5/28220/Wed Dec 23 06:28:08 2026
- Files scanned: Windows (.exe), macOS (.dmg), Linux (.deb)
- Result: PASSED
- Detections: 0
```
