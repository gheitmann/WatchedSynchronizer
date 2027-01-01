# WatchedSynchronizer

## Original project

- Original repository: https://github.com/antihero05/WatchedSynchronizer
- Original author(s): antihero05
- Licence: GNU General Public License v2.0 (see LICENSE).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

WatchedSynchronizer plugin for MediaPortal 1.39 (x86 and x64).

Ported to **MediaPortal 1.39** and built for **x86 and x64**. The plugin assembly is
AnyCPU, so the same DLL runs in both clients.

## Installation

Ready-made package: `dist/WatchedSynchronizer_0.5.4.5.mpe1` - install it from MediaPortal Configuration via
*Extensions -> File -> Install package*.

## Building

Requirements: Visual Studio Build Tools (MSBuild) and a MediaPortal 1.39
installation (`C:\Program Files\Team MediaPortal\MediaPortal` for the 64-bit
client, the x86 installation path for the 32-bit client).

```
msbuild WatchedSynchronizer/WatchedSynchronizer.csproj /t:Rebuild /p:Configuration=Release /p:Platform=AnyCPU ^
  /p:MediaPortalInstallPath="C:\Program Files\Team MediaPortal\MediaPortal\"
```

## Status

* builds against MediaPortal 1.39 (Release) with 0 errors
* process plugin starts in the x64 and x86 MediaPortal 1.39 test clients
* package passes release preflight and portable client start smoke test
* 0.5.4.5: guard worker queue event processing against malformed/stale events; null-safe debug logging

Origin and licence: see `NOTICE.md`.
