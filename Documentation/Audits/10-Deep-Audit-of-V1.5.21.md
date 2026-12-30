# Audit 10: deep audit of V1.5.21

Done on December 30, 2026, on commit `c5d712b`, before V1.5.21 was released. Everything ran on Linux with a simulated car, GPS, files and clock. **Nothing here was tried on an iPhone, on the road, or with an adapter or car.**

## Findings

Every mistake was first repeated on the old code with a test that failed. The same test passes now.

| Issue | Priority | Cause | Fix | Test |
| --- | --- | --- | --- | --- |
| [#135](https://github.com/JeffBSystems/bosvoro-garage/issues/135) OBD2 history and CSV logs came back after an incomplete erase | P0 | After a restart only drives were hidden while something could not be deleted. The history and the list of logs were simply read again | The moment of erasing also counts for the history and the logs, until everything is really gone. New measurements are shown and kept | `testWhatWasErasedInTheScannerDoesNotComeBackAfterARestart`, `testAnErasedHistoryThatIsReadableLaterStaysErased` and `testLeftoversInAJournalAndLogsThatCannotGoStayOutOfSight` |
| [#136](https://github.com/JeffBSystems/bosvoro-garage/issues/136) A drive that you start yourself included what was before the start | P1 | The first distance was counted from the last position before **Start** | Only what is measured from the start counts. Time in motion is never longer than the drive | `testADriveNeverHoldsWhatWasBeforeTheStart`. A drive that starts by itself is unchanged: `testAnAutomaticDriveStillCountsFromTheFirstFastFix` |
| [#137](https://github.com/JeffBSystems/bosvoro-garage/issues/137) No position anymore after iOS ended the stream | P1 | The task was finished, but still counted as running | The app asks again, each time with a longer pause. After five times without a position it stops and says so. Stopping, erasing and turning off are never undone by it | `testAPositionStreamThatEndsStartsAgain`, `testAPositionStreamThatKeepsEndingIsReportedAndNeverComesBackAfterStopping` and `testNoTaskGoesOnWithoutItsOwner` |
| [#138](https://github.com/JeffBSystems/bosvoro-garage/issues/138) Directions stopped after half an hour of driving | P1 | Without a speed from iOS the car counted as standing still | Without a speed the distance counts: two positions in a row, further away than the GPS can be wrong, and at least 50 meters. A new route does not start the half hour again | `testGuidanceGoesOnWhenTheSpeedIsNotKnown`: 45 minutes of driving without speed, and a parked car with positions that drift |
| [#116](https://github.com/JeffBSystems/bosvoro-garage/issues/116) Erasing could be reported as complete while that was unknown | P1 | "Could not look" was treated as "nothing there" | It is now reported as not deleted, and the older data stays hidden | `testNotKnowingWhatIsLeftIsNotSuccess` |
| [#119](https://github.com/JeffBSystems/bosvoro-garage/issues/119) The same measurement twice still reached the speed limit and the voice | P2 | The check looked at the last measurement, which was the same one | The check now looks at whether the measurement was really new | `testTheSameFixTwiceDoesNothing` |
| [#81](https://github.com/JeffBSystems/bosvoro-garage/issues/81) App lock: a late answer of Face ID | P1 | If the answer came just after the app went to the background, the cover was removed there, and *Immediately* did not count for that time away | The cover stays until the app is back in front. Coming back after the chosen time, and at least 3 seconds, asks again. The 3 seconds are there because the passcode screen of iOS also moves the app away for a moment | `testALateUnlockNeverOpensAnAppThatWasLeft` |
| Found here: the microphone | P2 | Without its owner, listening went on | Listening stops with its owner | `testTheMicrophoneAndTheLiveClockStopToo` |
| Found here: searching for adapters | P2 | Waiting for permission went on without its owner | Waiting stops with its owner | `testWaitingForPermissionStopsWithoutItsOwner`, with an imitation of Bluetooth |

## Tasks, timers and observers

All tasks that keep running were read: directions, GPS, the voice, live data, reconnecting, the hardware test, the microphone, the lamp, widgets, notifications and the web shop. The tests now look at the **task itself**, not only at whether its owner is gone: a task that only holds its owner weakly can otherwise wake up every second forever. That was the case for the clock of directions and the GPS task, and a test shows that both end now. The clock of live data had the same form and got the same fix. It ends when live data stops, which is tested; an owner that disappears during live data could not be made in a test, because the measurement itself holds it.

## Performance

Measured with an optimized build on the same computer, one at a time, twice. An iPhone gives other numbers; the difference between before and after is what counts.

| Measured | Before | After |
| --- | --- | --- |
| Time that one row of the live data log keeps the main thread busy | 0.21 ms, 99% within 0.33 ms | 0.03 ms, 99% within 0.07 ms |
| The same, with storage that needs 2 ms per write | 2.4 ms, 99% within 2.6 ms | 0.04 ms, 99% within 0.07 ms |
| Two percentiles over 15 minutes of answers | 0.045 ms | 0.001 ms |
| Processor time per row, both threads together | 0.22 ms | 0.24 ms |
| Memory during the log | +0.1 MB | +0.1 to 0.2 MB |
| Live data with a simulated adapter of 1 ms and 25 ms | 10.4 and 10.3 questions per second, 9.7% processor, 47 MB | The same |
| Saving the history, once per 30 seconds | 4 to 5 ms | Not changed |

So the log does not make measuring faster and uses no less processor time. It does mean that slow storage no longer holds up the screen and the measuring.

**How the log is written now.** One line at a time in the background, in the same order as before. At most 2,000 rows wait; if storage is so slow that more would be needed, the log stops with a message instead of filling the memory. An error is reported once, and measuring goes on. When live data stops, everything that was waiting is written first. After a crash, a file has everything except the rows of the last moment. The file is the same as before: no VIN, no license plate and no mileage.

**Looked at and left alone.** Asking the car faster: the pauses protect the adapter and the battery. Saving the history less often: more would be lost after a crash. GPS, Live Activities and widgets already send only changes.

## Cleanup

An index of the compiled code and a search of the source code were both used, and every candidate was checked by hand.

| Part | Result |
| --- | --- |
| Removed | Two imports of UIKit that were not used, in `RootView.swift` and `DashboardView.swift`, and the sorting of all answer times for each percentile |
| Not removed | 30 candidates: all are used by a screen, a column of the database or iOS itself |
| Dependencies | None that are not used. The app has no packages of others |
| `fatalError` | Only in `RowCoding.swift`, for kinds of data that no table has. Not reachable with data of a user |
| Forced values | Only for fixed values in the code and right after a check |
| `@unchecked Sendable` | Six types. Each uses one queue or lock, and says so |
| Ignored errors (`try?`) | Closing, optional details and reading with a fallback. The one that mattered is #116 |
| Database, backups and recovery | No new findings. The database was not changed |

## Tests

| Run | Result |
| --- | --- |
| Swift 6.2.4 and 6.4.3 | 1,065 of 1,068 pass with Swift 6.2.4. Swift 6.4.3 and the sanitizers were run before the warning of #139 was added; three run only on request |
| Five minutes of live data in real time | Passes |
| Thread Sanitizer | No data race in the app. One warning, the known false alarm about `Mutex` in `MicrophoneTurn.swift` |
| Address Sanitizer | No memory used wrongly. One test fails with it by nature, see [Testing](../Testing.md). Of the memory that is not given back, none is in the code that changed here |
| The new tests 100 to 260 times, with other tests at the same time | No failure |
| Screens | Only checked for types on Linux. Not built with the SDK of iOS |

## Found at the same time in a real car

A test report of V1.5.20 shows impossible fuel trims, timing and throttle position in one car, without a warning: [#139](https://github.com/JeffBSystems/bosvoro-garage/issues/139). The app calculates as the standard says. The cause is not known yet, so the app does not convert anything. It now warns when a number cannot be right while the engine runs:

- Fuel trim beyond 50%, or timing below -40° or above 60°
- While idling, a throttle that is more than 60% open together with an intake pressure below 50 kPa. A diesel with an open throttle has no such vacuum and gets no warning

One strange number is not enough: at least five, and a quarter of all measurements. Without a known engine speed the app says nothing. The Lock Screen, CarPlay and the widgets show the number without the warning. Tests: `DoubtTests`, with the bytes from the report.

## Not verified

The checks for an iPhone, adapter and car are in [the device test](../Device-Test-V1.5.21.md) and in [Testing](../Testing.md), under **V1.5.21**. The most important for this audit are 2.18, 2.19, 3.12 to 3.15, 4.11 and 4.12.
