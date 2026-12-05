# istar-acdata

What **Assetto Corsa**, **Assetto Corsa Competizione** and **Assetto Corsa EVO** share while they run, byte by byte,
and what the library reads from it. The headers under `src/acdata/` are the layout; these pages say where each field
comes from and what a real game wrote into it.

| Page | Covers |
|---|---|
| [Shared memory pages](Shared-memory-pages) | `acpmf_physics`, `acpmf_graphics`, `acpmf_static` of AC and ACC (`pages.h`): every field with its offset, and what ACC 1.9 wrote there |
| [Assetto Corsa EVO](Assetto-Corsa-EVO) | EVO's own graphics and static pages (`evo.h`) |
| [UDP: remote telemetry and broadcasting](UDP-remote-telemetry-and-broadcasting) | AC's remote telemetry on port 9996 (`remotetelemetry.h`) and ACC's broadcasting API (`broadcasting.h`) |
| [Running under Linux](Running-under-Linux) | How the pages reach a Linux program when the game runs in Proton |

## Sources, in order

| Source | Used as |
|---|---|
| Kunos, *ACC Shared Memory Documentation* v1.8.12 (PDF) | The reference for ACC's pages. Where the others disagree, the code follows the PDF, unless a capture says otherwise, and the disagreement is written at the field. |
| [mdjarv/assettocorsasharedmemory](https://github.com/mdjarv/assettocorsasharedmemory) (C#, MIT) | AC's layout, version 1.12 |
| [acc_shared_memory_rs](https://crates.io/crates/acc_shared_memory_rs) (Rust, MIT/Apache-2.0) | Cross-check for ACC; the source of `currentMaxRpm` as an int |
| [simapi](https://github.com/Spacefreak18/simapi) | Cross-check for AC and ACC |
| [dSyncro/acevo-shared-memory](https://github.com/dSyncro/acevo-shared-memory) (MIT), live-telemetry-evo, py-acevo | EVO's pages (see [Assetto Corsa EVO](Assetto-Corsa-EVO)) |
| The community *AC Remote Telemetry Documentation*; Kunos' broadcasting SDK (C#, shipped with ACC) | The UDP formats |
| **A capture of ACC 1.9** (smVersion `1.9`, a 12-minute practice session, 405 000 physics updates) | What the game actually writes. The column *ACC 1.9, live* on [Shared memory pages](Shared-memory-pages) comes from it. |

No code was taken from any of them. acr_telemetry is PolyForm Noncommercial: nothing here comes from it.

## What the capture settled

- **`currentMaxRpm` (physics, 588) is an int**, not the float the PDF and simapi have: ACC writes the static page's
  `maxRpm` there (8650 for the Huracán GT3 Evo).
- **No time is `INT_MAX`** (2147483647, the library's `NoTime`): `iBestTime`, `iDeltaLapTime` and the splits until
  there is one. The text fields show it as `35791:23:647`.
- **Gear: 0 is reverse, 1 neutral, 2 first.** ACC wrote 0 while the car rolled backwards.
- **`steerAngle` is positive to the left**, if the world axes are Direct3D's (x to the right, z forward), which the
  velocity and the heading agree with but nothing confirms independently.
- **`clutch`: 1 is engaged** (pedal up), 0 fully pressed.
- **`lastSectorTime` counts from the start of the lap**, not from the start of the sector: the second split is
  sector 1 + sector 2.
- **The out lap crosses the line without `completedLaps` rising**; the first timed lap ends with it going to 1.
- **`isValidLap` turns 0 at a track-limit violation and is 1 again at every crossing of the line.**
- **Nothing is written past byte 800 / 1588 / 784** of physics, graphics and static: the pages are 2048 bytes on disk,
  the rest stays zero.
- Fields ACC leaves at zero although the PDF lists them: `wheelLoad`, `camberRad`, `cgHeight`, `rideHeight`,
  `airDensity`, `mz`, `fx`, `fy` and others, marked *0 throughout* in the tables.

## Not yet checked against a game

- **Assetto Corsa (2014)**: everything. Its sectors and lap validity are not in its pages.
- **Assetto Corsa EVO**: everything; the game is in early access and the layout may still change.
- `allowTyreBlankets` and the other static flags the session did not exercise.
- The broadcasting API and the remote telemetry: built from the SDK and the documentation, with tests, never against
  the running game.
