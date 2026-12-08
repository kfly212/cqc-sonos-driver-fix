# Investigation notes (CQC 6.0.1, Sonos drivers)

Setup: six Sonos speakers, each with its own SonosZPPropS driver instance in one CQCServer.exe process.

## Symptom
All Sonos drivers lose their connection together every ~5 to 30 minutes (drop intervals after connect were
299 to 1700 s, not a fixed timer) and recover in ~5 to 7 s. `GetPositionInfo` fails with 0x80072EF1 (12017,
operation cancelled) locally, before any HTTP request is created.

## Ruled out
- Speakers and network (ping and HTTP on the speaker port fine through every drop).
- Other processes using Windows UPnP (separate probes with their own finder, subscriptions and 2 s polling never failed).
- The shared static finder (a test build with one finder per driver still failed all drivers together).
- Finder serial number changes, event bursts or silence before a drop, per-driver timers, connection age.
- Kernel activity at the drop (thread, DLL load/unload, process, registry) and WebIO/WinHTTP/TCP activity at the drop.
- The SSDP service: its UNSUBSCRIBE requests come ~0.7 s after each driver releases, so they are a consequence.
- Every non-Sonos driver: pausing each group (HTTP pollers, media, controllers, internal) did not stop the drops.

## What was found
- At one instant all Sonos service objects (IUPnPService, inside upnp.dll in CQCServer.exe) become invalid; each
  driver notices at its next poll. Polls run every ~2.09 s per speaker.
- With only one Sonos speaker running the drops stopped for the observed period, so the rate depends on the number
  of speakers.
- An earlier retry that waited and retried the same objects never helped. Releasing and rebuilding the objects
  (this fix) recovers every time in ~200 ms (one speaker takes 2 to 4 s).

## Result of the fix
Over two logs (evening and next morning) all 70-odd retries succeeded on the first attempt, with no lost
connection reported by CQC and drivers staying connected for 9+ hours. The underlying faults still happen
(roughly every 2 to 5 minutes), now hidden.

## Open
The cause of the simultaneous invalidation in the Windows UPnP client is unknown.
