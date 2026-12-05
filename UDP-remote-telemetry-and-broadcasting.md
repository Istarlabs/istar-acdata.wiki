# UDP: remote telemetry and broadcasting

Two network interfaces, one per game. The library builds the requests and parses the replies; the socket stays in the
application. **Neither has been checked against the running game yet**: both are built from their documentation, with
tests.

## Assetto Corsa: remote telemetry (`remotetelemetry.h`)

No Kunos documentation exists. The layout follows the community *AC Remote Telemetry Documentation*, which gives
neither padding nor text encoding: C's natural alignment and UTF-16 text give exactly the datagram sizes existing
clients tell the replies apart by. ACC does not answer on this port.

1. The client sends a **handshaker** to UDP port **9996**: 12 bytes, three `i32` little-endian: identifier 1, version 1
   (both unused by the game) and the operation.
2. Operation 0 (*handshake*): the game answers with a `HandshakerResponse`.
3. Operation 1 (*subscribe update*): `RtCarInfo` of the player's car at every physics step. Operation 2 (*subscribe
   spot*): `RtLap` of every car at the end of its lap. Operation 3 (*dismiss*) stops it.

A reply is told apart by its size:

| Size | Reply | Content |
|---:|---|---|
| 408 | `HandshakerResponse` | car name, driver name (50 × UTF-16 each), identifier `i32` (4242), version `i32` (1), track name, track config (50 × UTF-16 each) |
| 328 | `RtCarInfo` | see below |
| 212 | `RtLap` | car identifier `i32`, lap `i32`, driver name, car name (50 × UTF-16 each), time `i32` (ms) |

`RtCarInfo`: identifier `char` (`'a'`), 3 bytes padding, size `i32`, speed in km/h, mph, m/s (3 × `f32`), six
flags of one byte each at 20 to 25 (ABS enabled, ABS in action, TC in action, TC enabled, in pit, engine limiter on), 2 bytes
padding, g vertical, horizontal, frontal (3 × `f32`), lap time, last lap, best lap, lap count (4 × `i32`, ms), gas,
brake, clutch, engine rpm, steer (5 × `f32`), gear `i32`, cg height `f32`, then fourteen wheel arrays (4 × `f32`):
wheel angular speed, slip angle, slip angle at the contact patch, slip ratio, tyre slip, nd slip, load, dy, mz, tyre
dirt level, camber (radians), tyre radius, loaded radius, suspension height; then the car's normalized position (0 at
the start line to 1), its slope and its coordinates (3 × `f32`).

- Egocentrix/AC-UDP-Connection reads the last two flags (in pit, engine limiter) two bytes later, at 26 and 27; C's
  layout and rickwest/ac-remote-telemetry-client agree on 24 and 25, which the library follows.
- The documentation does not give the order of the wheel arrays; the shared memory's (front left, front right, rear
  left, rear right) is assumed.

## ACC: broadcasting API (`broadcasting.h`)

What ACC offers spectator and overlay tools, from Kunos' broadcasting SDK (C#, shipped with the game). ACC listens on
the port configured in `Documents/Assetto Corsa Competizione/Config/broadcasting.json`, which also holds the
connection and command passwords.

The messages have **variable length** (texts, lists), so they are read field by field, never copied as structs:
little-endian, `bool` as one byte, a **text is a `u16` length followed by that many UTF-8 bytes**. A message is cut
short, or of an unknown type, ends in a `ParseError`.

### Requests (what the library writes)

| Type | Request | Body |
|---:|---|---|
| 1 | register | protocol version `u8` (4), display name, connection password, update interval `i32` (ms), command password |
| 9 | unregister | connection id `i32` |
| 10 | entry list | connection id `i32` |
| 11 | track data | connection id `i32` |

### Messages (what ACC sends)

The first byte is the type.

| Type | Message | Fields, in order |
|---:|---|---|
| 1 | registration result | connection id `i32` · success `bool` · commands accepted `bool` (0: read-only) · error message (text) |
| 2 | realtime update | event index `u16` · session index `u16` · session type `u8` · phase `u8` · session time `f32` (ms) · session end time `f32` (ms) · focused car index `i32` · camera set, camera, HUD page (3 texts) · replay playing `bool` · *only if it is:* replay session time, remaining time (2 × `f32`) · time of day `f32` (s since midnight) · ambient °C `i8` · track °C `i8` · clouds, rain, wetness (3 × `u8`, tenths) · best session lap (*lap*) |
| 3 | realtime car update | car index `u16` · driver index `u16` · driver count `u8` · gear `u8` (the SDK subtracts 2: −1 reverse, 0 neutral) · world x, y, yaw (3 × `f32`) · location `u8` · km/h `u16` · position, cup position, track position (3 × `u16`, from 1) · spline position `f32` (0 to 1) · laps `u16` · delta `i32` (ms to the best session lap) · best session lap, last lap, current lap (3 × *lap*) |
| 4 | entry list | connection id `i32` · count `u16` · car indexes (count × `u16`); an entry list car follows for each |
| 5 | track data | connection id `i32` · track name (text) · track id `i32` · track metres `i32` · then camera sets and HUD pages, not read |
| 6 | entry list car | car index `u16` · car model `u8` (`cars.h`) · team name (text) · race number `i32` · cup category `u8` · current driver index `i8` · nationality `u16` · driver count `u8` · per driver: first, last, short name (3 texts), category `u8`, nationality `u16` |
| 7 | broadcasting event | type `u8` · message (text, often a lap time) · time `i32` (ms) · car index `i32` |

A *lap*: lap time `i32` (ms, `NoTime` if none) · car index `u16` · driver index `u16` · split count `u8` · splits
(count × `i32`, `NoTime` for a sector not driven) · invalid, valid for best, out lap, in lap (4 × `bool`).

### Enums

| Enum | Values |
|---|---|
| Session type | 0 practice, 4 qualifying, 9 superpole, 10 race, 11 hotlap, 12 hotstint, 13 hotlap superpole, 14 replay |
| Session phase | 0 none, 1 starting, 2 pre-formation, 3 formation lap, 4 pre-session, 5 session, 6 session over, 7 post-session, 8 result UI |
| Car location | 0 none, 1 track, 2 pit lane, 3 pit entry, 4 pit exit |
| Cup category | 0 overall/pro, 1 pro-am, 2 am, 3 silver, 4 national |
| Driver category | 0 bronze, 1 silver, 2 gold, 3 platinum |
| Event type | 0 none, 1 green flag, 2 session over, 3 penalty message, 4 accident, 5 lap completed, 6 best session lap, 7 best personal lap |
