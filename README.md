# BMJ Software Scoop bucket

[![Tests](https://github.com/bmjsoftware/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/bmjsoftware/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/bmjsoftware/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/bmjsoftware/scoop-bucket/actions/workflows/excavator.yml)

Apps from [BMJ Software](https://bmjsoftware.github.io) for [Scoop](https://scoop.sh), the Windows command-line installer.

## Install

```pwsh
scoop bucket add bmjsoftware https://github.com/bmjsoftware/scoop-bucket
scoop install bmjsoftware/yumram
```

## Apps

| App | What it is |
|---|---|
| [YUMRAM](https://bmjsoftware.github.io/yumram/) | Free, open-source all-in-one PC care for Windows. It keeps RAM free, cleans junk, removes programs completely, checks your security, includes a free VPN, and explains every program in plain words. No ads, no tracking. |

Manifests update automatically when a new GitHub release comes out. YUMRAM's settings, undo backups, threat rules, quarantine and ClamAV are kept between updates.

Also on winget (pending review): `winget install BMJSoftware.YUMRAM`.
