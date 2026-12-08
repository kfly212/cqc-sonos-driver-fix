# CQC Sonos driver fix: keeps the Sonos drivers connected

A modified **SonosZPPropS** server driver for [Charmed Quark Controller (CQC)](https://github.com/charmedquark) that
stops the Sonos drivers from showing "lost connection" every few minutes.

**Unofficial and untested outside one system. Use at your own risk, no warranty.**

## Compatibility (read this first)

- **Built for and tested only on CQC 6.0.1.** The DLL is a **32-bit (x86)** build, because CQC 6.0.x is a 32-bit
  product (`CQCServer.exe` is x86). It was tested on 64-bit Windows, where CQC runs under WOW64 and is installed in
  `Program Files (x86)`. A 64-bit DLL could not be loaded by the 32-bit server.
- Built from the CQC `master` branch ("Final changes for 6.0.1", April 2021):
  - CQC_Dev commit `8933efb5d51b3c0cb43afe1220cdc86187389f93`
  - CID_Dev (CIDLib) commit `f743d3bc8a7af0e6b6af43bb79d2c602c3be889c`
- The DLL links against the `_6_0` CQC/CIDLib libraries (`CIDLib_6_0`, `CIDUPnP_6_0`, `CIDKernel_6_0`,
  `CQCKit_6_0`, `CQCDriver_6_0`). It is **not tested on any other CQC version** and may crash CQCServer.exe on one
  whose libraries differ. If you run a different version, build from source instead (see below).

## The problem

With several Sonos speakers, all the Sonos drivers lost their connection at the same instant every ~5 to 30 minutes
and reconnected ~5 s later. The failing call was `GetPositionInfo` (error 0x80072EF1, "operation cancelled"),
failing locally inside the Windows UPnP client (`upnp.dll`) before any network request was sent. The speakers and
network were fine. Fewer Sonos speakers meant fewer drops. The root cause was not found; this driver hides it.

## What the driver does differently

1. **In-place retry (the fix).** When a poll fails, the driver releases and rebuilds its UPnP device and service
   objects and repeats the query, up to 3 attempts 1 s apart (typically ~200 ms). If all fail it drops the connection
   as before. In testing, every retry worked on the first attempt and CQC logged no lost connections.
2. **Own UPnP finder per driver** (instead of one finder shared by all Sonos drivers). This did not remove the
   drops by itself but is part of the tested build.
3. **AV transport query every 5 s instead of 2 s.** Side effect: the playback-position field updates every 5 s.
4. **Logging by the driver's verbosity setting:** "RETRY attempt N of 3 FAILED" / "RETRY gave up" at Medium or
   higher; "RETRY OK" at High only; nothing at Low.

## Install

1. Stop CQC.
2. In your CQC `Bin` folder, **back up** the existing `SonosZPPropS_6_0.dll` (same folder, new name).
3. Copy `bin/SonosZPPropS_6_0.dll` into `Bin`. Check it against `bin/SHA256SUMS.txt`.
4. Start CQC.

To roll back: stop CQC, delete the DLL, rename your backup to `SonosZPPropS_6_0.dll`, start CQC.

## Contents

- `bin/` the built DLL and its SHA-256
- `source/` the two modified files (`SonosZPPropS_DriverImpl.cpp` / `.hpp`; keep CRLF line endings)
- `patches/sonos-driver.patch` the same changes as a diff against the commits above
  (apply with `git apply --ignore-whitespace` from the CQC_Dev root)
- `docs/investigation-notes.md` what was tested and ruled out

## Building

CQC builds on CIDLib, so build CIDLib first (see the CQC docs, AdvancedTopics/CQCDevelopment). Use the **master**
branch for 6.0.1 (the `develop` branch is 6.0.8, and a Dev build is a debug build the production install can't run).
Build the driver in Prod mode with `CIDBuild /Target=SonosZPPropS`; the DLL ends up in the Prod result folder.

## Licence

MIT, as CQC (copyright Dean Roddey, 2020). See `LICENSE`. The modified file is derived from CQC source.
