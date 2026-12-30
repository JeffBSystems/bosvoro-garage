# Audit 7: navigation and microphone (V1.5.21)

Done on December 30, 2026, on commit `2228cf9`, before V1.5.21 was released. Every finding was first reproduced with a test on the unchanged code, unless the table says otherwise. Everything ran on Linux with simulated GPS, words, servers and cars. **Nothing here was tried on an iPhone, with a real microphone, adapter or car.**

## Findings

| Issue | Priority | Cause | Fix | Tests |
| --- | --- | --- | --- | --- |
| [#116](https://github.com/JeffBSystems/bosvoro-garage/issues/116) Deleted data comes back | P0 | An unreadable file was merged later without knowing what was deleted. After an incomplete erase the old file was shown again, and trying again removed new places | `DriveBook` remembers what was deleted and when everything was erased, and applies both to the file. The app does this at the start, before the file is shown | `testDeletedDataDoesNotComeBackWhenTheFileCanBeReadAgain`, `testOldDataIsGoneAfterAnIncompleteEraseAndNewDataStays` |
| [#117](https://github.com/JeffBSystems/bosvoro-garage/issues/117) Late answers during erasing | P0 | Navigation was still on while the data was erased | `DriveCenter.halt()` stops GPS, microphone, voice, clock and requests before the first record goes. Late answers of an older round do nothing. If erasing fails, everything goes on | `testNothingComesBackAfterErasing`, `testAFailedEraseGoesOn`, `testLocationPermissionThatComesTooLate` |
| [#118](https://github.com/JeffBSystems/bosvoro-garage/issues/118) Speed limit rules | P1 | `@` without a value was read outside its list. Rules for one direction were not read | An empty side is unknown. Rules for the own direction go first; without a direction only a limit that fits both counts | `testStrangeRulesNeverCrashAndDirectionsCount` |
| [#119](https://github.com/JeffBSystems/bosvoro-garage/issues/119) Recording choices and measurements | P1 | Stop and off only had effect for one moment, and measurements were kept while recording was off. The time of a measurement was not checked | A drive after **Stop** waits for three minutes of standing still. Off stops a drive that started by itself and keeps nothing. Only measurements of the last 15 seconds count, and a clock that is set back does not block new ones. Turning navigation off and on again is a new choice | `testAStoppedDriveDoesNotStartAgainWhileDriving`, `testTurningOffAutomaticStopsWhatStartedByItself`, `testOptedOutMeasurementsAreNotKept`, `testOnlyFreshMeasurementsCount` |
| [#120](https://github.com/JeffBSystems/bosvoro-garage/issues/120) Scanner record without navigation | P1 | The record was updated every time the app opened | Only while navigation is on | `testTheScannerRecordNeedsNavigation` |
| [#121](https://github.com/JeffBSystems/bosvoro-garage/issues/121) Microphone | P1 | Asking for permission and turning on were one step, every attempt had its own queue, and the same words started the wait again | Asking and turning on are separate, with a check in between. There is one queue for the microphone, and each step is only undone if it was done. Calls, device changes and a restart of the sound of iOS stop listening, and the earlier sound settings return | `testAnAnswerAfterStoppingDoesNotOpenTheMicrophone`, `testTheSameWordsAgainDoNotKeepTheMicrophoneOn`, `testOnlyWhatWasTurnedOnIsTurnedOff`, `testTurnsNeverOverlap`. Overlap, tap, calls and Bluetooth were found by reading the code, not reproduced |
| [#122](https://github.com/JeffBSystems/bosvoro-garage/issues/122) Totals after 2,000 drives | P2 | Totals were counted from the list, and the oldest drives leave it | Drives that leave the list are added to a sum without their details | `testTotalsKeepWhatNoLongerFits` |
| [#114](https://github.com/JeffBSystems/bosvoro-garage/issues/114) Second scan in one connection | P1 | The tick of a complete scan stayed after an incomplete or failed one | The last scan decides | `testAnIncompleteScanAfterACompleteOne` |

Checked and in order: results of an older attempt already could not start a search (`testAnOlderRoundCannotSearch`), and no words or places go into the error log, only numbers of errors.

## The rest of the app

| Part | How it was checked | Result |
| --- | --- | --- |
| OBD2 and Bluetooth | All tests, and the code since V1.5.12 read again: allowed commands, combined questions, reconnecting, clearing | One finding, #114. One unreachable second definition of the pause between questions was removed; no other unused code for polling was found |
| Swift 6 concurrency | Swift 6 mode with both compilers, no warnings in the app; every `@unchecked Sendable`, task, timer and observer looked at | The microphone, #121 |
| SQLite, backup and restore, imports | All tests, including released databases and broken files; no migration was changed | Nothing new |
| PDF, costs, currencies and mileage | All tests, and the PDF code since V1.5.12 read again | Nothing new. Drawing a PDF is done by iOS and needs an iPhone |
| Privacy | Error log, consent, addresses that the app may use, and what stays after erasing | #116, #117 and #120 |
| Widgets and Live Activities | All tests, and the code read again | Nothing new. Their appearance needs an iPhone |
| Translations | All 4,129 texts in six languages, with their blanks | Complete; one new text added |
| Errors that are ignored | Every `try?` looked at | Turning off the microphone was one; it now goes into the error log |
| Unused and double code | Every name that is used only once, and blocks of six equal lines | Nothing else. The code for graphs is only used by tests, on purpose, for [V1.6](../V1.6.md) |

## Not verified

The checks for an iPhone, adapter and car are in [Testing](../Testing.md), under **V1.5.21**.
