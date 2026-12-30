# Audit 8: second audit of V1.5.21

Done on December 30, 2026, on commit `d1c1588`, before V1.5.21 was released. Everything ran on Linux with simulated GPS, notifications, profiles, servers and cars. **Nothing here was tried on an iPhone, with real notifications, GPS, a microphone, adapter or car.**

How a finding was confirmed:

- **A:** its test fails on the unchanged code
- **B:** its test needs new code to run, and fails when only the fix is taken out
- **C:** found by reading code that only runs on iOS; it only had a type check

## Findings

| Issue | Priority | Cause | Fix | Confirmed |
| --- | --- | --- | --- | --- |
| [#116](https://github.com/JeffBSystems/bosvoro-garage/issues/116) Deletions lost after a restart | P0 | What was deleted or added while the file was unreadable was only in memory | It goes in a file next to the unreadable one and survives a crash or restart, just like an incomplete erase | A: `testDeletionsAndNewDrivesSurviveARestart`, `testAnIncompleteEraseSurvivesARestart` |
| [#128](https://github.com/JeffBSystems/bosvoro-garage/issues/128) The same for the OBD2 history | P1 | As above | As above | A: `testScannerDeletionsSurviveARestart` |
| [#119](https://github.com/JeffBSystems/bosvoro-garage/issues/119) A gap in the GPS counted as standing still | P1 | After **Stop**, three minutes without measurements were enough for a new drive. A clock that was changed did the same, and made a drive longer or shorter | Only still being within 100 meters after three minutes counts. The clock is compared with a counter that always goes on | A: `testAGapWithoutMeasurementsIsNotAStandstill`. B: `testAChangedClockIsNotAStandstillAndNotALongerDrive` |
| [#123](https://github.com/JeffBSystems/bosvoro-garage/issues/123) Signing notifications depend on the database and are not checked | P1 | One plan for all notifications, skipped after a read error. The page never asked iOS what was planned, and a late answer put back an earlier choice | The signing part is planned by itself, also if the app cannot open its database. The page shows what iOS has planned, also after returning from the Settings | B: `testSigningDoesNotNeedTheDatabase`, `testTheLastTapWins`; also `testTheUserSeesWhetherSomethingIsPlanned` |
| [#126](https://github.com/JeffBSystems/bosvoro-garage/issues/126) Late speed limit after turning it off | P1 | The question went on | It is canceled, and its answer ignored | A: `testTurningOffLimitsStopsTheQuestion` |
| [#129](https://github.com/JeffBSystems/bosvoro-garage/issues/129) Delete all drives also deletes a new one | P1 | A drive can start by itself while the question is open | The running drive stays | B: `testDeletingAllKeepsADriveThatJustStarted` |
| [#130](https://github.com/JeffBSystems/bosvoro-garage/issues/130) Test report keeps an earlier success | P1 | *Values read* was never taken back, and the voltage of the adapter was enough for it. After a lost connection, *Fault codes read* stayed too | A read starts without both ticks. Only a value of the car counts. The last attempt to clear decides as well | A: `testValuesOfAnEarlierReadDoNotCount`. B: `testTheLastClearingCountsInTheReport` |
| [#124](https://github.com/JeffBSystems/bosvoro-garage/issues/124) An hour off when the clock goes back | P2 | A local time that comes twice | A time in UTC | B: `testExactMomentsAroundTheClockChange` |
| [#125](https://github.com/JeffBSystems/bosvoro-garage/issues/125) Profiles in pieces or binary | P2 | Only readable XML in one piece was found | The structure of the signed package is followed, with strict limits | B: `testProfilesInOtherShapes` |
| [#127](https://github.com/JeffBSystems/bosvoro-garage/issues/127) Uncertain limits shown as certain | P2 | Changing signs, and the times 00:00-00:00 and after 24:00, were not seen as unclear | No limit is shown | B: `testLimitsThatAreNotCertain` |
| [#131](https://github.com/JeffBSystems/bosvoro-garage/issues/131) Notification switches | P2 | Choices were read before waiting for iOS, and the permission only once | Read after the answer, and again when the app comes back | C |
| [#121](https://github.com/JeffBSystems/bosvoro-garage/issues/121) Microphone | P2 | An option of iOS that is only for turning the sound off was also given when turning it on | Removed there | C |

Two tests from before were changed, because their data only passed through the mistake of #119. `testAStoppedDriveDoesNotStartAgainWhileDriving` and `testADriveWithALimitAndAVoice` expected a new drive after a gap without any measurement. They now give measurements of a car that stands still first. What they check is the same.

## Checked and in order

| Part | How it was checked | Result |
| --- | --- | --- |
| App Signing | Limits of the status, summer and winter time in three time zones, signing again, many damaged and cut off versions of the made-up profiles, and the texts | No number of days is assumed, nothing from the profile goes into the log, and no text asks to delete the app |
| GPS | Double, impossible, old and future measurements, tunnels of two and six minutes, a jump of 90 km | `testStrangeMeasurementsAddNothing`. More than five minutes without GPS is not counted as distance |
| Totals | 2,103 drives | Today, this week and in total are right: `testTotalsAboveTwoThousandDrives` |
| Microphone | The order of turning on and off, failures halfway, calls, a changed device, leaving the page and late results | Nothing else. Needs an iPhone |
| OBD2 | All tests, the hardware test and safe mode read again: scan, car, adapter and connection belong together | Only #130. Nothing was added to what the app may send |
| Swift 6 concurrency | Both compilers, every task, observer, `@unchecked Sendable` and `nonisolated(unsafe)` looked at | Nothing else |
| SQLite, migrations, backup, restore, imports, currencies, PDF, parts, tools and costs | All tests, including released databases and damaged files. Transactions and the change of currency were read again. No migration was changed | Nothing new |
| Errors that are ignored | Every `try?` looked at | Nothing new |
| Translations | All texts in the six other languages, with their blanks | Complete |
| Widgets, Live Activities and CarPlay | All tests; the code for the Live Activity read again. CarPlay only shows the Live Activity and widgets | Nothing new. Their appearance needs an iPhone |
| Screens, Dynamic Type and accessibility | A type check, and labels and icons in the changed screens | Not tried. This needs an iPhone |
| Copyright and brand | The checks of the repository | Unchanged |

## Known limits

- iOS decides whether and when a notification appears. The app can only ask iOS what is planned
- Places, drives and records of the navigation are not in a backup; the app, the [privacy policy](../../PRIVACY.md) and [Backup and restore](../Backup-Restore.md) say so
- Ten minutes without GPS still ends a drive that is running: when a car stands still, iOS often sends nothing either. After a very long tunnel a second drive follows
- The choice after **Stop** is not remembered if the app is closed completely
- If a file next to an unreadable one is damaged itself, it is left alone and does not count. **Erase all data** removes it. *This turned out to be a mistake: deleted data could come back. Solved in [audit 9](9-Follow-up-Audit-of-V1.5.21.md) (#133)*

## Not verified

The checks for an iPhone, adapter and car are in [Testing](../Testing.md), under **V1.5.21**.
