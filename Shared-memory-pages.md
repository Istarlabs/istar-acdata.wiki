# Shared memory pages

`pages.h`. The three pages Assetto Corsa and Assetto Corsa Competizione write, as the structs the library copies them
into.

- **Little-endian, 4-byte alignment**, as Kunos' C structs: the offsets below are what the compiler gives the structs,
  and the tests assert the sizes and the offsets that matter.
- **Text is UTF-16** (Windows' `wchar_t`), ending at the first zero.
- **Wheel arrays: front left, front right, rear left, rear right.** `4 × 3 × f32` is one vector per wheel.
- **Times are milliseconds**; `2147483647` (`NoTime`) means there is none yet.
- **Enum values are the game's numbers**; a value the library has no name for is kept as the number.
- Assetto Corsa fills physics up to `localVelocity` (its version 1.12 layout) and its own, shorter graphics page
  (`AcGraphics`). Fields marked *AC only* stay zero in ACC.

*ACC 1.9, live* is the range a recorded ACC 1.9 session wrote while the game was live (status 2): a practice session
with the Lamborghini Huracán GT3 Evo at the Nürburgring. *0 throughout* means the field never held anything else: some
of those ACC does not fill, others the session did not exercise.

### Physics (800 bytes)

| Offset | Type | Field | Meaning | ACC 1.9, live |
|---:|---|---|---|---|
| 0 | i32 | `packetId` |  | 127 to 405220 |
| 4 | f32 | `gas` | 0 to 1. | 0 to 1 |
| 8 | f32 | `brake` | 0 to 1. | 0 to 1 |
| 12 | f32 | `fuel` | Kilograms, says the PDF. EVO: litres. | 0, 62 |
| 16 | i32 | `gear` | 0 reverse, 1 neutral, 2 first gear: the PDF does not say; the community readers have it so, and ACC 1.9 writes 0 while the car moves backwards. | 0 to 7 |
| 20 | i32 | `rpm` |  | -227 to 8672 |
| 24 | f32 | `steerAngle` | -1 to 1. | -1 to 1 |
| 28 | f32 | `speedKmh` |  | 0 to 238.5 |
| 32 | 3 × f32 | `velocity` | World coordinates. | -55.2 to 63.89 |
| 44 | 3 × f32 | `accG` | G, world coordinates. | -92.47 to 6.035 |
| 56 | 4 × f32 | `wheelSlip` |  | 0 to 926 |
| 72 | 4 × f32 | `wheelLoad` | Not filled by ACC. | 0 throughout |
| 88 | 4 × f32 | `wheelPressure` |  | 0 to 28.95 |
| 104 | 4 × f32 | `wheelAngularSpeed` | rad/s. | -110 to 203.2 |
| 120 | 4 × f32 | `tyreWear` |  | 0 throughout |
| 136 | 4 × f32 | `tyreDirtyLevel` |  | 0 throughout |
| 152 | 4 × f32 | `tyreCoreTemp` |  | 0 to 108.9 |
| 168 | 4 × f32 | `camberRad` | Radians. Not filled by ACC. | 0 throughout |
| 184 | 4 × f32 | `suspensionTravel` |  | -0.00804 to 0.1069 |
| 200 | f32 | `drs` |  | 0 throughout |
| 204 | f32 | `tc` | Traction control in action. | 0, 1 |
| 208 | f32 | `heading` |  | -3.141 to 3.141 |
| 212 | f32 | `pitch` |  | -0.1398 to 0.1184 |
| 216 | f32 | `roll` |  | -0.1238 to 0.1203 |
| 220 | f32 | `cgHeight` | Not filled by ACC. | 0 throughout |
| 224 | 5 × f32 | `carDamage` | Front, rear, left, right, centre. | 0 throughout |
| 244 | i32 | `numberOfTyresOut` |  | 0 throughout |
| 248 | i32 | `pitLimiterOn` |  | 0, 1 |
| 252 | f32 | `abs` | ABS in action. | 0, 1 |
| 256 | f32 | `kersCharge` | AC only. | 0 throughout |
| 260 | f32 | `kersInput` | AC only. | 0 throughout |
| 264 | i32 | `autoshifterOn` |  | 0, 1 |
| 268 | 2 × f32 | `rideHeight` | Front, rear. Not filled by ACC. | 0 throughout |
| 276 | f32 | `turboBoost` |  | 0 to 0.02091 |
| 280 | f32 | `ballast` |  | 0 throughout |
| 284 | f32 | `airDensity` | Not filled by ACC. | 0 throughout |
| 288 | f32 | `airTemp` |  | 0 to 27.21 |
| 292 | f32 | `roadTemp` |  | 0 to 28.13 |
| 296 | 3 × f32 | `localAngularVel` | Local coordinates. | -3.121 to 2.137 |
| 308 | f32 | `finalFF` | The force feedback signal the game sends to the wheel. | -2.303 to 3.256 |
| 312 | f32 | `performanceMeter` | AC only. | 0 throughout |
| 316 | i32 | `engineBrake` | AC only. | 0 throughout |
| 320 | i32 | `ersRecoveryLevel` | AC only. | 0 throughout |
| 324 | i32 | `ersPowerLevel` | AC only. | 0 throughout |
| 328 | i32 | `ersHeatCharging` | AC only. | 0 throughout |
| 332 | i32 | `ersIsCharging` | AC only. | 0 throughout |
| 336 | f32 | `kersCurrentKJ` | AC only. | 0 throughout |
| 340 | i32 | `drsAvailable` | AC only. | 0 throughout |
| 344 | i32 | `drsEnabled` | AC only. | 0 throughout |
| 348 | 4 × f32 | `brakeTemp` |  | 0 to 663.9 |
| 364 | f32 | `clutch` | 0 to 1. | 0 to 1 |
| 368 | 4 × f32 | `tyreTempI` | AC only. | 0 throughout |
| 384 | 4 × f32 | `tyreTempM` | AC only. | 0 throughout |
| 400 | 4 × f32 | `tyreTempO` | AC only. | 0 throughout |
| 416 | i32 | `isAIControlled` |  | 0 throughout |
| 420 | 4 × 3 × f32 | `tyreContactPoint` |  | -807.1 to 724 |
| 468 | 4 × 3 × f32 | `tyreContactNormal` |  | -0.2349 to 1 |
| 516 | 4 × 3 × f32 | `tyreContactHeading` |  | -1 to 1 |
| 564 | f32 | `brakeBias` | Front share; ACC's dash shows it with a per-car offset. | 0, 0.75 |
| 568 | 3 × f32 | `localVelocity` | Local coordinates. The last field Assetto Corsa 1.12 writes. | -15.62 to 66.21 |
| 580 | i32 | `p2pActivation` | AC only. | 0 throughout |
| 584 | i32 | `p2pStatus` | AC only. | 0 throughout |
| 588 | i32 | `currentMaxRpm` | An int, as acc_shared_memory_rs reads it; the PDF and simapi say float. ACC 1.9 writes the static page's maxRpm here (8650 for the Huracan GT3 Evo), which as a float would be a denormal. EVO writes an int as well. | 0, 8650 |
| 592 | 4 × f32 | `mz` | Not filled by ACC. | 0 throughout |
| 608 | 4 × f32 | `fx` | Not filled by ACC. | 0 throughout |
| 624 | 4 × f32 | `fy` | Not filled by ACC. | 0 throughout |
| 640 | 4 × f32 | `slipRatio` |  | -21.57 to 42.02 |
| 656 | 4 × f32 | `slipAngle` |  | -1.541 to 0.7422 |
| 672 | i32 | `tcInAction` |  | 0 throughout |
| 676 | i32 | `absInAction` |  | 0 throughout |
| 680 | 4 × f32 | `suspensionDamage` |  | 0 throughout |
| 696 | 4 × f32 | `tyreTemp` |  | 0 to 108.9 |
| 712 | f32 | `waterTemp` |  | 0 to 87.54 |
| 716 | 4 × f32 | `brakePressure` | EVO: the braking torque per wheel, Nm. | 0 to 0.75 |
| 732 | i32 | `frontBrakeCompound` |  | 0, 1 |
| 736 | i32 | `rearBrakeCompound` |  | 0, 1 |
| 740 | 4 × f32 | `padLife` |  | 0, 29 |
| 756 | 4 × f32 | `discLife` |  | 0, 32 |
| 772 | i32 | `ignitionOn` |  | 0, 1 |
| 776 | i32 | `starterEngineOn` |  | 0, 1 |
| 780 | i32 | `isEngineRunning` |  | 0, 1 |
| 784 | f32 | `kerbVibration` | The vibrations ACC sends to the force feedback, meant for motion rigs and shakers. | -0.1 to 0.09995 |
| 788 | f32 | `slipVibrations` |  | -1 to 1 |
| 792 | f32 | `gVibrations` | EVO: the road texture's vibrations. | -0.9999 to 0.9999 |
| 796 | f32 | `absVibrations` |  | -1, 0, 1 |

### AccGraphics (1588 bytes)

| Offset | Type | Field | Meaning | ACC 1.9, live |
|---:|---|---|---|---|
| 0 | i32 | `packetId` |  | 1 to 133110 |
| 4 | i32 (`Status`) | `status` |  | 2 |
| 8 | i32 (`SessionType`) | `session` |  | 0 throughout |
| 12 | 15 × UTF-16 | `currentTime` |  | `-:--:---`, `0:00:007`, `0:00:015` |
| 42 | 15 × UTF-16 | `lastTime` |  | `2:40:145`, `35791:23:647` |
| 72 | 15 × UTF-16 | `bestTime` |  | `35791:23:647` |
| 102 | 15 × UTF-16 | `split` |  | `-:--:---`, `0:00:002`, `0:00:007` |
| 132 | i32 | `completedLaps` |  | 0, 1 |
| 136 | i32 | `position` |  | 1 |
| 140 | i32 | `iCurrentTime` | Milliseconds. | 0 to 293928 |
| 144 | i32 | `iLastTime` | Milliseconds, NoTime before the first lap. | 160145, 2147483647 |
| 148 | i32 | `iBestTime` | Milliseconds, NoTime until a valid lap. | 2147483647 |
| 152 | f32 | `sessionTimeLeft` |  | -1 |
| 156 | f32 | `distanceTraveled` |  | 0 to 1.041e+04 |
| 160 | i32 | `isInPit` |  | 0 throughout |
| 164 | i32 | `currentSectorIndex` |  | 0, 1, 2 |
| 168 | i32 | `lastSectorTime` | Milliseconds. | 0 to 272076 |
| 172 | i32 | `numberOfLaps` |  | 0 throughout |
| 176 | 33 × UTF-16 | `tyreCompound` |  | `dry_compound` |
| 244 | f32 | `replayTimeMultiplier` |  | 0 throughout |
| 248 | f32 | `normalizedCarPosition` | 0 at the start line to 1 at the finish. | 0 to 1 |
| 252 | i32 | `activeCars` |  | 1 |
| 256 | 60 × 3 × f32 | `carCoordinates` |  | -805.9 to 722.6 |
| 976 | 60 × i32 | `carId` |  | 0 throughout |
| 1216 | i32 | `playerCarId` |  | 0 throughout |
| 1220 | f32 | `penaltyTime` |  | 0 throughout |
| 1224 | i32 (`FlagType`) | `flag` |  | 0 throughout |
| 1228 | i32 (`PenaltyType`) | `penalty` |  | 0 throughout |
| 1232 | i32 | `idealLineOn` |  | 1 |
| 1236 | i32 | `isInPitLane` |  | 0, 1 |
| 1240 | f32 | `surfaceGrip` |  | 0 throughout |
| 1244 | i32 | `mandatoryPitDone` |  | 0 throughout |
| 1248 | f32 | `windSpeed` | m/s. | 0 throughout |
| 1252 | f32 | `windDirection` | Radians. | 0 throughout |
| 1256 | i32 | `isSetupMenuVisible` |  | 0 throughout |
| 1260 | i32 | `mainDisplayIndex` |  | 4 |
| 1264 | i32 | `secondaryDisplayIndex` |  | 0 throughout |
| 1268 | i32 | `tc` | Traction control level. | 6 |
| 1272 | i32 | `tcCut` |  | 0 throughout |
| 1276 | i32 | `engineMap` |  | 1 |
| 1280 | i32 | `abs` | ABS level. | 6 |
| 1284 | f32 | `fuelXLap` | Litres. | 3.04 |
| 1288 | i32 | `rainLights` |  | 0 throughout |
| 1292 | i32 | `flashingLights` |  | 0 throughout |
| 1296 | i32 | `lightsStage` |  | 0, 1 |
| 1300 | f32 | `exhaustTemperature` |  | 50.59 to 543.4 |
| 1304 | i32 | `wiperLv` |  | 0 throughout |
| 1308 | i32 | `driverStintTotalTimeLeft` | Milliseconds. | -1000 |
| 1312 | i32 | `driverStintTimeLeft` | Milliseconds. | -353582 to -1000 |
| 1316 | i32 | `rainTyres` |  | 0 throughout |
| 1320 | i32 | `sessionIndex` |  | 0 throughout |
| 1324 | f32 | `usedFuel` |  | 0 throughout |
| 1328 | 15 × UTF-16 | `deltaLapTime` |  | `-:--:---` |
| 1360 | i32 | `iDeltaLapTime` |  | 0 throughout |
| 1364 | 15 × UTF-16 | `estimatedLapTime` |  | `35791:23:647` |
| 1396 | i32 | `iEstimatedLapTime` | Milliseconds, NoTime without a best lap to estimate from. | 2147483647 |
| 1400 | i32 | `isDeltaPositive` |  | 0 throughout |
| 1404 | i32 | `iSplit` |  | 0 to 188901 |
| 1408 | i32 | `isValidLap` |  | 0, 1 |
| 1412 | f32 | `fuelEstimatedLaps` |  | 20.39 |
| 1416 | 33 × UTF-16 | `trackStatus` |  | `SCHNELL` |
| 1484 | i32 | `missingMandatoryPits` |  | 255 |
| 1488 | f32 | `clock` | Time of day, seconds. | 3.24e+04 to 3.285e+04 |
| 1492 | i32 | `directionLightsLeft` |  | 0 throughout |
| 1496 | i32 | `directionLightsRight` |  | 0 throughout |
| 1500 | i32 | `globalYellow` |  | 0, 1 |
| 1504 | i32 | `globalYellow1` |  | 0, 1 |
| 1508 | i32 | `globalYellow2` |  | 0, 1 |
| 1512 | i32 | `globalYellow3` |  | 0, 1 |
| 1516 | i32 | `globalWhite` |  | 0 throughout |
| 1520 | i32 | `globalGreen` |  | 0, 1 |
| 1524 | i32 | `globalChequered` |  | 0 throughout |
| 1528 | i32 | `globalRed` |  | 0, 1 |
| 1532 | i32 | `mfdTyreSet` |  | 0 throughout |
| 1536 | f32 | `mfdFuelToAdd` |  | 0 throughout |
| 1540 | f32 | `mfdTyrePressureLf` |  | 25.6 |
| 1544 | f32 | `mfdTyrePressureRf` |  | 25.6 |
| 1548 | f32 | `mfdTyrePressureLr` |  | 25.2 |
| 1552 | f32 | `mfdTyrePressureRr` |  | 25.2 |
| 1556 | i32 (`TrackGripStatus`) | `trackGripStatus` |  | 1 |
| 1560 | i32 (`RainIntensity`) | `rainIntensity` |  | 0 throughout |
| 1564 | i32 (`RainIntensity`) | `rainIntensityIn10min` |  | 0 throughout |
| 1568 | i32 (`RainIntensity`) | `rainIntensityIn30min` |  | 0 throughout |
| 1572 | i32 | `currentTyreSet` |  | 2 |
| 1576 | i32 | `strategyTyreSet` |  | 2 |
| 1580 | i32 | `gapAhead` | Milliseconds. | 0 throughout |
| 1584 | i32 | `gapBehind` |  | 0 throughout |

### AcGraphics: Assetto Corsa's graphics page

Assetto Corsa's own graphics page (its version 1.13 layout) is shorter than ACC's. Its start is ACC's; from `carCoordinates` on it differs.

| Offset | Type | Field | Meaning |
|---:|---|---|---|
| 0 | i32 | `packetId` |  |
| 4 | i32 (`Status`) | `status` |  |
| 8 | i32 (`SessionType`) | `session` |  |
| 12 | 15 × UTF-16 | `currentTime` |  |
| 42 | 15 × UTF-16 | `lastTime` |  |
| 72 | 15 × UTF-16 | `bestTime` |  |
| 102 | 15 × UTF-16 | `split` |  |
| 132 | i32 | `completedLaps` |  |
| 136 | i32 | `position` |  |
| 140 | i32 | `iCurrentTime` |  |
| 144 | i32 | `iLastTime` |  |
| 148 | i32 | `iBestTime` |  |
| 152 | f32 | `sessionTimeLeft` |  |
| 156 | f32 | `distanceTraveled` |  |
| 160 | i32 | `isInPit` |  |
| 164 | i32 | `currentSectorIndex` |  |
| 168 | i32 | `lastSectorTime` |  |
| 172 | i32 | `numberOfLaps` |  |
| 176 | 33 × UTF-16 | `tyreCompound` |  |
| 244 | f32 | `replayTimeMultiplier` |  |
| 248 | f32 | `normalizedCarPosition` |  |
| 252 | 3 × f32 | `carCoordinates` | The player's car only. |
| 264 | f32 | `penaltyTime` |  |
| 268 | i32 (`FlagType`) | `flag` |  |
| 272 | i32 | `idealLineOn` |  |
| 276 | i32 | `isInPitLane` |  |
| 280 | f32 | `surfaceGrip` |  |
| 284 | i32 | `mandatoryPitDone` |  |

### StaticInfo (784 bytes)

| Offset | Type | Field | Meaning | ACC 1.9, live |
|---:|---|---|---|---|
| 0 | 15 × UTF-16 | `smVersion` |  | `1.9` |
| 30 | 15 × UTF-16 | `acVersion` |  | `1.7` |
| 60 | i32 | `numberOfSessions` |  | 0 throughout |
| 64 | i32 | `numCars` |  | 0, 1 |
| 68 | 33 × UTF-16 | `carModel` | ACC: the Kunos id, as in cars.h. | `lamborghini_huracan_gt3_evo` |
| 134 | 33 × UTF-16 | `track` |  | `nurburgring` |
| 200 | 33 × UTF-16 | `playerName` |  | the player's profile |
| 266 | 33 × UTF-16 | `playerSurname` |  | the player's profile |
| 332 | 33 × UTF-16 | `playerNick` |  | the player's profile |
| 400 | i32 | `sectorCount` |  | 0, 3 |
| 404 | f32 | `maxTorque` | Not filled by ACC. | 0 throughout |
| 408 | f32 | `maxPower` | Not filled by ACC. | 0 throughout |
| 412 | i32 | `maxRpm` |  | 0, 8650 |
| 416 | f32 | `maxFuel` |  | 0, 120 |
| 420 | 4 × f32 | `suspensionMaxTravel` | Not filled by ACC. | 0 throughout |
| 436 | 4 × f32 | `tyreRadius` | Not filled by ACC. | 0 throughout |
| 452 | f32 | `maxTurboBoost` |  | 0 throughout |
| 456 | f32 | `deprecated1` |  | 0 throughout |
| 460 | f32 | `deprecated2` |  | 0 throughout |
| 464 | i32 | `penaltiesEnabled` |  | 0 throughout |
| 468 | f32 | `aidFuelRate` |  | 0 throughout |
| 472 | f32 | `aidTireRate` |  | 0 throughout |
| 476 | f32 | `aidMechanicalDamage` |  | 0 throughout |
| 480 | f32 | `allowTyreBlankets` | A float in the PDF; mdjarv and simapi read an int. Unchecked against the game. | 0 throughout |
| 484 | f32 | `aidStability` |  | 0, 1 |
| 488 | i32 | `aidAutoClutch` |  | 0, 1 |
| 492 | i32 | `aidAutoBlip` |  | 0, 1 |
| 496 | i32 | `hasDrs` | AC only. | 0 throughout |
| 500 | i32 | `hasErs` | AC only. | 0 throughout |
| 504 | i32 | `hasKers` | AC only. | 0 throughout |
| 508 | f32 | `kersMaxJ` | AC only. | 0 throughout |
| 512 | i32 | `engineBrakeSettingsCount` | AC only. | 0 throughout |
| 516 | i32 | `ersPowerControllerCount` | AC only. | 0 throughout |
| 520 | f32 | `trackSplineLength` | AC only. | 0 throughout |
| 524 | 15 × UTF-16 | `trackConfiguration` | AC only. 15 characters: the PDF gives no length, mdjarv and simapi say 15, and only 15 adds up to ACC's 784 bytes (acc_shared_memory_rs reads 33 and is off from here on). | `track config` |
| 556 | f32 | `ersMaxJ` | AC only. | 0 throughout |
| 560 | i32 | `isTimedRace` | AC only. | 0 throughout |
| 564 | i32 | `hasExtraLap` | AC only. | 0 throughout |
| 568 | 33 × UTF-16 | `carSkin` | AC only. | empty |
| 636 | i32 | `reversedGridPositions` | AC only. | 0 throughout |
| 640 | i32 | `pitWindowStart` | Seconds into the race. | 0 throughout |
| 644 | i32 | `pitWindowEnd` |  | 0 throughout |
| 648 | i32 | `isOnline` |  | 0 throughout |
| 652 | 33 × UTF-16 | `dryTyresName` |  | empty |
| 718 | 33 × UTF-16 | `wetTyresName` |  | empty |

