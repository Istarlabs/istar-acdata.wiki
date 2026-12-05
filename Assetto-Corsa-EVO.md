# Assetto Corsa EVO

`evo.h`. From version 0.6, EVO writes `acevo_pmf_physics`, `acevo_pmf_graphics` and `acevo_pmf_static`.

- **The physics page is ACC's** 800-byte layout ([Shared memory pages](Shared-memory-pages)), read with
  `parsePhysics(page, Game::AssettoCorsaEvo)`, with three fields used differently: `fuel` is litres, and the fields
  marked *EVO* there.
- **The graphics and static pages are EVO's own.** Kunos documents them in the forum thread *ACE Shared Memory API
  Documentation* (2026), whose Google Doc could not be read for this library. The layout follows the C header of
  [dSyncro/acevo-shared-memory](https://github.com/dSyncro/acevo-shared-memory) (MIT), cross-checked against
  live-telemetry-evo's field reference (its physics offsets checked against the game) and py-acevo.
- **Packed to 4 bytes, with 8-byte integers.** Without `#pragma pack(push, 4)` a compiler aligns the `u64` fields to 8
  and every offset after the first moves; the nested structs with such a field are declared under the pragma too.
  Read a packed `u64` by value, never through a reference.
- **Text is single bytes**, not UTF-16. Flags are `u8`.
- **Its enums are its own**: session type, flags (not ACC's numbers), car location, engine type, starting grip.
- The game is in early access: the static page's `smVersion` says which layout is written. **Nothing here has been
  checked against the running game.**

### EvoGraphics (4900 bytes)

| Offset | Type | Field | Meaning |
|---:|---|---|---|
| 0 | i32 | `packetId` |  |
| 4 | i32 (`Status`) | `status` |  |
| 8 | [EvoCarId](#evocarid) | `focusedCarId` | The car the camera shows. |
| 24 | [EvoCarId](#evocarid) | `playerCarId` |  |
| 40 | u16 | `rpm` |  |
| 42 | u8 | `isRpmLimiterOn` |  |
| 43 | u8 | `isChangeUpRpm` |  |
| 44 | u8 | `isChangeDownRpm` |  |
| 45 | u8 | `tcActive` |  |
| 46 | u8 | `absActive` |  |
| 47 | u8 | `escActive` |  |
| 48 | u8 | `launchActive` |  |
| 49 | u8 | `isIgnitionOn` |  |
| 50 | u8 | `isEngineRunning` |  |
| 51 | u8 | `kersIsCharging` |  |
| 52 | u8 | `isWrongWay` |  |
| 53 | u8 | `isDrsAvailable` |  |
| 54 | u8 | `batteryIsCharging` |  |
| 55 | u8 | `isMaxKjPerLapReached` |  |
| 56 | u8 | `isMaxChargeKjPerLapReached` |  |
| 58 | i16 | `displaySpeedKmh` |  |
| 60 | i16 | `displaySpeedMph` |  |
| 62 | i16 | `displaySpeedMs` |  |
| 64 | f32 | `pitspeedingDelta` |  |
| 68 | i16 | `gearInt` | As Physics::gear: 0 reverse, 1 neutral. |
| 72 | f32 | `rpmPercent` | 0 to 1. |
| 76 | f32 | `gasPercent` |  |
| 80 | f32 | `brakePercent` |  |
| 84 | f32 | `handbrakePercent` |  |
| 88 | f32 | `clutchPercent` |  |
| 92 | f32 | `steeringPercent` | -1 to 1. |
| 96 | f32 | `ffbStrength` |  |
| 100 | f32 | `carFfbMultiplier` |  |
| 104 | f32 | `waterTemperaturePercent` |  |
| 108 | f32 | `waterPressureBar` |  |
| 112 | f32 | `fuelPressureBar` |  |
| 116 | i8 | `waterTemperatureC` |  |
| 117 | i8 | `airTemperatureC` |  |
| 120 | f32 | `oilTemperatureC` |  |
| 124 | f32 | `oilPressureBar` |  |
| 128 | f32 | `exhaustTemperatureC` |  |
| 132 | f32 | `gForcesX` |  |
| 136 | f32 | `gForcesY` |  |
| 140 | f32 | `gForcesZ` |  |
| 144 | f32 | `turboBoost` |  |
| 148 | f32 | `turboBoostLevel` |  |
| 152 | f32 | `turboBoostPerc` |  |
| 156 | i32 | `steerDegrees` | The steering wheel's rotation from centre, degrees. |
| 160 | f32 | `currentKm` |  |
| 164 | u32 | `totalKm` |  |
| 168 | u32 | `totalDrivingTimeS` |  |
| 172 | i32 | `timeOfDayHours` |  |
| 176 | i32 | `timeOfDayMinutes` |  |
| 180 | i32 | `timeOfDaySeconds` |  |
| 184 | i32 | `deltaTimeMs` |  |
| 188 | i32 | `currentLapTimeMs` |  |
| 192 | i32 | `predictedLapTimeMs` |  |
| 196 | f32 | `fuelLiterCurrentQuantity` |  |
| 200 | f32 | `fuelLiterCurrentQuantityPercent` |  |
| 204 | f32 | `fuelLiterPerKm` |  |
| 208 | f32 | `kmPerFuelLiter` |  |
| 212 | f32 | `currentTorque` | Nm. |
| 216 | i32 | `currentBhp` |  |
| 220 | [EvoTyreState](#evotyrestate) | `tyreLf` |  |
| 476 | [EvoTyreState](#evotyrestate) | `tyreRf` |  |
| 732 | [EvoTyreState](#evotyrestate) | `tyreLr` |  |
| 988 | [EvoTyreState](#evotyrestate) | `tyreRr` |  |
| 1244 | f32 | `npos` | 0 at the start line to 1 at the finish. |
| 1248 | f32 | `kersChargePerc` |  |
| 1252 | f32 | `kersCurrentPerc` |  |
| 1256 | f32 | `controlLockTime` |  |
| 1260 | [EvoDamageState](#evodamagestate) | `carDamage` |  |
| 1388 | i32 (`EvoCarLocation`) | `carLocation` |  |
| 1392 | [EvoPitInfo](#evopitinfo) | `pitInfo` |  |
| 1456 | f32 | `fuelLiterUsed` |  |
| 1460 | f32 | `fuelLiterPerLap` |  |
| 1464 | f32 | `lapsPossibleWithFuel` |  |
| 1468 | f32 | `batteryTemperature` |  |
| 1472 | f32 | `batteryVoltage` |  |
| 1476 | f32 | `instantaneousFuelLiterPerKm` |  |
| 1480 | f32 | `instantaneousKmPerFuelLiter` |  |
| 1484 | f32 | `gearRpmWindow` |  |
| 1488 | [EvoInstrumentation](#evoinstrumentation) | `instrumentation` |  |
| 1616 | [EvoInstrumentation](#evoinstrumentation) | `instrumentationMinLimit` |  |
| 1744 | [EvoInstrumentation](#evoinstrumentation) | `instrumentationMaxLimit` |  |
| 1872 | [EvoElectronics](#evoelectronics) | `electronics` |  |
| 2000 | [EvoElectronics](#evoelectronics) | `electronicsMinLimit` |  |
| 2128 | [EvoElectronics](#evoelectronics) | `electronicsMaxLimit` |  |
| 2256 | [EvoElectronics](#evoelectronics) | `electronicsIsModifiable` |  |
| 2384 | i32 | `totalLapCount` |  |
| 2388 | u32 | `currentPos` |  |
| 2392 | u32 | `totalDrivers` |  |
| 2396 | i32 | `lastLaptimeMs` |  |
| 2400 | i32 | `bestLaptimeMs` |  |
| 2404 | i32 (`EvoFlagType`) | `flag` |  |
| 2408 | i32 (`EvoFlagType`) | `globalFlag` |  |
| 2412 | u32 | `maxGears` |  |
| 2416 | i32 (`EvoEngineType`) | `engineType` |  |
| 2420 | u8 | `hasKers` |  |
| 2421 | u8 | `isLastLap` |  |
| 2422 | 33 × char | `performanceModeName` |  |
| 2456 | f32 | `diffCoastRawValue` |  |
| 2460 | f32 | `diffPowerRawValue` |  |
| 2464 | i32 | `raceCutGainedTimeMs` |  |
| 2468 | i32 | `distanceToDeadline` |  |
| 2472 | f32 | `raceCutCurrentDelta` |  |
| 2476 | [EvoSessionState](#evosessionstate) | `sessionState` |  |
| 2732 | [EvoTimingState](#evotimingstate) | `timingState` |  |
| 2988 | i32 | `playerPing` |  |
| 2992 | i32 | `playerLatency` |  |
| 2996 | i32 | `playerCpuUsage` |  |
| 3000 | i32 | `playerCpuUsageAvg` |  |
| 3004 | i32 | `playerQos` |  |
| 3008 | i32 | `playerQosAvg` |  |
| 3012 | i32 | `playerFps` |  |
| 3016 | i32 | `playerFpsAvg` |  |
| 3020 | 33 × char | `driverName` |  |
| 3053 | 33 × char | `driverSurname` |  |
| 3086 | 33 × char | `carModel` |  |
| 3119 | u8 | `isInPitBox` |  |
| 3120 | u8 | `isInPitLane` |  |
| 3121 | u8 | `isValidLap` |  |
| 3124 | 60 × 3 × f32 | `carCoordinates` |  |
| 3844 | f32 | `gapAhead` | Seconds. |
| 3848 | f32 | `gapBehind` |  |
| 3852 | u8 | `activeCars` |  |
| 3856 | f32 | `fuelPerLap` |  |
| 3860 | f32 | `fuelEstimatedLaps` |  |
| 3864 | [EvoAssistsState](#evoassistsstate) | `assistsState` |  |
| 3928 | f32 | `maxFuel` | Litres. |
| 3932 | f32 | `maxTurboBoost` |  |
| 3936 | u8 | `useSingleCompound` |  |
| 3940 | 60 × [EvoCarId](#evocarid) | `carIds` | The ids of the cars in carCoordinates. |

### EvoStaticInfo (208 bytes)

| Offset | Type | Field | Meaning |
|---:|---|---|---|
| 0 | 15 × char | `smVersion` |  |
| 15 | 15 × char | `acEvoVersion` |  |
| 32 | i32 (`EvoSessionType`) | `session` |  |
| 36 | 33 × char | `sessionName` |  |
| 69 | u8 | `eventId` |  |
| 70 | u8 | `sessionId` |  |
| 72 | i32 (`EvoStartingGrip`) | `startingGrip` |  |
| 76 | f32 | `startingAmbientTemperatureC` |  |
| 80 | f32 | `startingGroundTemperatureC` |  |
| 84 | u8 | `isStaticWeather` |  |
| 85 | u8 | `isTimedRace` |  |
| 86 | u8 | `isOnline` |  |
| 88 | i32 | `numberOfSessions` |  |
| 92 | 33 × char | `nation` |  |
| 128 | f32 | `longitude` |  |
| 132 | f32 | `latitude` |  |
| 136 | 33 × char | `track` |  |
| 169 | 33 × char | `trackConfiguration` |  |
| 204 | f32 | `trackLengthM` |  |

### EvoCarId (16 bytes)

| Offset | Type | Field | Meaning |
|---:|---|---|---|
| 0 | u64 | `a` |  |
| 8 | u64 | `b` |  |

### EvoTyreState (256 bytes)

| Offset | Type | Field | Meaning |
|---:|---|---|---|
| 0 | f32 | `slip` |  |
| 4 | u8 | `lock` |  |
| 8 | f32 | `tyrePressure` | psi. |
| 12 | f32 | `tyreTemperatureC` | °C. |
| 16 | f32 | `brakeTemperatureC` |  |
| 20 | f32 | `brakePressure` |  |
| 24 | f32 | `tyreTemperatureLeft` | Inner, centre and outer edge, °C. |
| 28 | f32 | `tyreTemperatureCenter` |  |
| 32 | f32 | `tyreTemperatureRight` |  |
| 36 | 33 × char | `tyreCompoundFront` |  |
| 69 | 33 × char | `tyreCompoundRear` |  |
| 104 | f32 | `tyreNormalizedPressure` | 0 to 1 within the target range. |
| 108 | f32 | `tyreNormalizedTemperatureLeft` |  |
| 112 | f32 | `tyreNormalizedTemperatureCenter` |  |
| 116 | f32 | `tyreNormalizedTemperatureRight` |  |
| 120 | f32 | `brakeNormalizedTemperature` |  |
| 124 | f32 | `tyreNormalizedTemperatureCore` |  |
| 128 | 128 × char | `reserved` |  |

### EvoDamageState (128 bytes)

| Offset | Type | Field | Meaning |
|---:|---|---|---|
| 0 | f32 | `damageFront` |  |
| 4 | f32 | `damageRear` |  |
| 8 | f32 | `damageLeft` |  |
| 12 | f32 | `damageRight` |  |
| 16 | f32 | `damageCenter` |  |
| 20 | f32 | `damageSuspensionLf` |  |
| 24 | f32 | `damageSuspensionRf` |  |
| 28 | f32 | `damageSuspensionLr` |  |
| 32 | f32 | `damageSuspensionRr` |  |
| 36 | 92 × char | `reserved` |  |

### EvoPitInfo (64 bytes)

| Offset | Type | Field | Meaning |
|---:|---|---|---|
| 0 | i8 | `damage` |  |
| 1 | i8 | `fuel` |  |
| 2 | i8 | `tyresLf` |  |
| 3 | i8 | `tyresRf` |  |
| 4 | i8 | `tyresLr` |  |
| 5 | i8 | `tyresRr` |  |
| 6 | 58 × char | `reserved` |  |

### EvoElectronics (128 bytes)

| Offset | Type | Field | Meaning |
|---:|---|---|---|
| 0 | i8 | `tcLevel` |  |
| 1 | i8 | `tcCutLevel` |  |
| 2 | i8 | `absLevel` |  |
| 3 | i8 | `escLevel` |  |
| 4 | i8 | `ebbLevel` |  |
| 8 | f32 | `brakeBias` | Front share, 0.56 = 56 % front. |
| 12 | i8 | `engineMapLevel` |  |
| 16 | f32 | `turboLevel` |  |
| 20 | i8 | `ersDeploymentMap` |  |
| 24 | f32 | `ersRechargeMap` |  |
| 28 | u8 | `isErsHeatChargingOn` |  |
| 29 | u8 | `isErsOvertakeModeOn` |  |
| 30 | u8 | `isDrsOpen` |  |
| 31 | i8 | `diffPowerLevel` |  |
| 32 | i8 | `diffCoastLevel` |  |
| 33 | i8 | `frontBumpDamperLevel` |  |
| 34 | i8 | `frontReboundDamperLevel` |  |
| 35 | i8 | `rearBumpDamperLevel` |  |
| 36 | i8 | `rearReboundDamperLevel` |  |
| 37 | u8 | `isIgnitionOn` |  |
| 38 | u8 | `isPitlimiterOn` |  |
| 39 | i8 | `activePerformanceMode` |  |
| 40 | 88 × char | `reserved` |  |

### EvoInstrumentation (128 bytes)

| Offset | Type | Field | Meaning |
|---:|---|---|---|
| 0 | i8 | `mainLightStage` |  |
| 1 | i8 | `specialLightStage` |  |
| 2 | i8 | `cockpitLightStage` |  |
| 3 | i8 | `wiperLevel` |  |
| 4 | u8 | `rainLights` |  |
| 5 | u8 | `directionLightLeft` |  |
| 6 | u8 | `directionLightRight` |  |
| 7 | u8 | `flashingLights` |  |
| 8 | u8 | `warningLights` |  |
| 9 | i8 | `selectedDisplayIndex` |  |
| 10 | 16 × i8 | `displayCurrentPageIndex` |  |
| 26 | u8 | `areHeadlightsVisible` |  |
| 27 | 101 × char | `reserved` |  |

### EvoSessionState (256 bytes)

| Offset | Type | Field | Meaning |
|---:|---|---|---|
| 0 | 33 × char | `phaseName` |  |
| 33 | 15 × char | `timeLeft` |  |
| 48 | i32 | `timeLeftMs` |  |
| 52 | 15 × char | `waitTime` |  |
| 68 | i32 | `totalLap` |  |
| 72 | i32 | `currentLap` |  |
| 76 | i32 | `lightsOn` |  |
| 80 | i32 | `lightsMode` |  |
| 84 | f32 | `lapLengthKm` |  |
| 88 | i32 | `endSessionFlag` |  |
| 92 | 15 × char | `timeToNextSession` |  |
| 107 | u8 | `disconnectedFromServer` |  |
| 108 | u8 | `restartSeasonEnabled` |  |
| 109 | u8 | `uiEnableDrive` |  |
| 110 | u8 | `uiEnableSetup` |  |
| 111 | u8 | `isReadyToNextBlinking` |  |
| 112 | u8 | `showWaitingForPlayers` |  |
| 113 | 140 × char | `reserved` |  |

### EvoTimingState (256 bytes)

| Offset | Type | Field | Meaning |
|---:|---|---|---|
| 0 | 15 × char | `currentLaptime` |  |
| 15 | 15 × char | `deltaCurrent` |  |
| 32 | i32 | `deltaCurrentP` | +1 slower, -1 faster, 0 hidden. |
| 36 | 15 × char | `lastLaptime` |  |
| 51 | 15 × char | `deltaLast` |  |
| 68 | i32 | `deltaLastP` |  |
| 72 | 15 × char | `bestLaptime` |  |
| 87 | 15 × char | `idealLaptime` |  |
| 102 | 15 × char | `totalTime` |  |
| 117 | u8 | `isInvalid` |  |
| 118 | 137 × char | `reserved` |  |

### EvoAssistsState (64 bytes)

| Offset | Type | Field | Meaning |
|---:|---|---|---|
| 0 | u8 | `autoGear` |  |
| 1 | u8 | `autoBlip` |  |
| 2 | u8 | `autoClutch` |  |
| 3 | u8 | `autoClutchOnStart` |  |
| 4 | u8 | `manualIgnitionEStart` |  |
| 5 | u8 | `autoPitLimiter` |  |
| 6 | u8 | `standingStartAssist` |  |
| 8 | f32 | `autoSteer` |  |
| 12 | f32 | `arcadeStabilityControl` |  |
| 16 | 48 × char | `reserved` |  |

