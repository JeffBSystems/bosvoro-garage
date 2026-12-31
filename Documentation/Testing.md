# Testing

## Status of V1.5.30

While it was made, this version was called V1.5.21. The audit reports keep that name.

| Check | Result |
| --- | --- |
| Core tests on Linux (Swift 6.2.4 and 6.4.3) | 1,123 of 1,126 pass with both; the other three run only on request (five minutes of live data in real time, run again for V1.5.30; the export of texts to translate; and real files with exchange rates) |
| Long sessions on Linux (`SoakTests`) | As many questions as 30, 60 and 120 minutes with the real adapter, simulated and without waiting: 67,856 questions, 407,282 measurements, no lost connection and no timeout. Memory: 53.9 MB at 30 minutes, 55.5 MB at 120. A short version runs with every test; `BG_SOAK=1` runs all of it. Real time, Bluetooth and iOS were not part of it |
| Fault code library of V1.5.30 | **Not done on an iPhone yet**. The table, places, searching, unknown codes and all translations are tested on Linux (`CodeLibraryTests`, `TranslationTests`). The meaning of 922 of the 931 codes in the table was compared with an independent open-source list; the other nine were looked up in service bulletins and other public pages. No workshop manual was used, and nobody has checked the causes and checks with a real car. The screens only had a type check |
| New live values, graphs, dashboards and the car's own tests of V1.5.30 | **Not done on an iPhone or with a car yet**. Decoding, groups, calculations and gaps are tested on Linux with a simulated car (`ExtendedValuesTests`). The screens only had a type check |
| Navigation next to live data | Simulated: ten GPS positions per second while the scanner measures. No measurement was lost and the drive was right. **Not tried in a car yet** |
| Speed on Linux (optimized, before and after) | Writing the live data log holds up the main thread for 0.03 ms per row instead of 0.21 ms, and 0.04 instead of 2.4 ms with slow storage. The number of questions per second and the processor use are the same. The numbers are in [audit 10](Audits/10-Deep-Audit-of-V1.5.21.md); an iPhone was not measured |
| Thread Sanitizer on Linux (Swift 6.2.4) | All tests were run with it for V1.5.8 and again for V1.5.21. No data race in the app. The one warning for V1.5.21, in `MicrophoneTurn.swift`, is a false alarm: the tool does not see the lock `Mutex` of Swift. A program with only that lock gives the same warning, and the same code with another lock gives none. It only sees what runs on Linux: not the interface, the widgets or iOS itself |
| Address Sanitizer on Linux (Swift 6.2.4) | All tests were run with it for V1.5.21. No memory was used wrongly. One test fails with it by nature: the one that limits memory while importing a large file, because the tool keeps freed memory. Without the tool it passes. It also lists memory that is not given back; the places looked at are in the Linux version of Foundation, for searching text and for files that cannot be read. iOS has its own version. For the scanner there is a separate test: after 12 connections that were stopped, lost or broken off, nothing stays in memory. Memory use on an iPhone was not measured |
| Build and use of V1.5.9 (build 42) on an iPhone | PDF files were made on an iPhone by the owner, who found the old logo in them (#89). The rest was checked with V1.5.9.1 |
| Build and use of V1.5.9.1 (build 43) on an iPhone | Built with Xtool and used by the owner on December 27, 2026. Good: the About page, the logo in PDF reports, the widgets, live data on the Home Screen with the simulated adapter, importing a PDF invoice, making a backup and scanning a document. Not reported: warnings during the build, the properties of PDF files, Erase all data, and importing a full backup or an SQL file |
| Build and use of V1.5.9.2 (build 44) on an iPhone | **Not done yet**. PDF files are made by iOS, so for #91 and #95 only the contents and the source code are checked on Linux |
| Build and use of V1.5.10 (build 45) on an iPhone | **Not done yet**. #98 to #102 are in screens and PDF files, which do not run on Linux: there only the logic behind them and the source code are checked |
| Build and use of V1.5.11 (build 46) on an iPhone | Installed and used by the owner on December 27, 2026, who reports that it works, with **Settings > About** as the point to check. The other points of the checklist were not reported one by one |
| Build and use of V1.5.12 (build 47) on an iPhone | **Not done yet**. Restoring (#104) and the saved scan (#106) run completely on Linux. For #105 only the division over pages does; drawing the PDF is done by iOS |
| Build and use of V1.5.13 (build 48) on an iPhone | **Not done yet**. When a PDF still fits the settings is tested on Linux; the buttons themselves only had a type check |
| Build and use of V1.5.14 (build 49) on an iPhone | Installed by the owner on December 29, 2026: the app starts on iOS 27.0.1 and its error log had no entries of this version. Safe mode itself, with its two questions and Face ID, has not been reported yet |
| Build and use of V1.5.15 (build 50) on an iPhone | Installed and used by the owner on December 29, 2026, on iOS 27.0.1, for the first test with a real adapter. The transmission values are only tested with a simulated car: the real car does not list them |
| Build and use of V1.5.16 (build 51) on an iPhone | Installed and used by the owner on December 29, 2026, on iOS 27.0.1 with the real adapter and car. Good: asking the silent car once more (#108), reading codes and values, and faster live data with combined questions. The other points of the checklist are not reported; see [the second test](OBD2-Bluetooth.md#second-test-v1516) |
| Reports from an iPhone about V1.5.30 (#141 to #144) | **Not verified on an iPhone or on the road yet**. The two mistakes in choosing the road, the long wait after an error and the missing small road at speed were repeated on the old code first. The rest is tested with simulated GPS and cars. The real server was asked on December 31, 2026: it refused most questions with HTTP 504 within minutes of good answers. The old question for a large area almost never got a complete answer; the new one did in two seconds, when the server took it. If the server refuses for minutes, there is still no limit, and the app says why. With its real map data of a city, a town and the countryside, and a simulated position on each road up to 8 meters off, the app showed 97 to 100% of the limits on the map and never one of another road. With only the Dutch data in the app, on simulated drives over roads of OpenStreetMap, it showed 90 to 96% in towns and the countryside and 84 to 91% around a motorway junction. On 0.5 to 4% of the distance it had another limit than OpenStreetMap; which of the two is right was not checked on the road |
| Search bar and microphone of V1.5.30 (build 57) | **Not done on an iPhone yet**. Tested on Linux with simulated words, and the order of turning the sound on and off with a simulated microphone. The real microphone, Bluetooth headsets, calls and the speech recognition of iOS cannot be tested there |
| Search list, icon on the map and new layout of V1.5.30 (build 57, #140) | **Not done on an iPhone yet**. The drawings, the choice, erasing the photo and the saved places while typing are tested on Linux. The screens only had a type check, so how they look and feel has not been seen |
| Navigation in the app of V1.5.30 (build 57) | **Not done on an iPhone yet**. Tested on Linux with a simulated car and made-up routes: turns, timing of the voice, leaving the route, tunnels, arrival and the red speed. Real routes of Apple, the moving map, the voice in the background and driving cannot be tested there |
| App Signing of V1.5.30 (build 57) | **Not done on an iPhone yet**. Reading the date, the status, the time left and the notifications are tested on Linux with made-up profiles. No profile of Xtool or Apple was used, and the screens only had a type check |
| Follow-up audit of V1.5.21 (#126, #132, #133, #134) | Each problem was repeated on the old code first, see [the report](Audits/9-Follow-up-Audit-of-V1.5.21.md). All simulated: no real iPhone, GPS, internet connection, adapter or car |
| Second audit of V1.5.21 (#116, #119, #121, #123 to #131) | Regression tests that fail on the old code or without the fix, see [the report](Audits/8-Second-Audit-of-V1.5.21.md). All simulated: no real notification, GPS, microphone, adapter or car |
| Audit of V1.5.21 (#114, #116 to #122) | 14 new tests failed on the code before the audit and pass now, see [the report](Audits/7-Navigation-and-Microphone.md). All simulated: no real GPS, iPhone, adapter or car |
| Speed, limits, drives and voice of V1.5.20 (build 55) | **Not done on an iPhone yet**. Tested on Linux with simulated GPS and a simulated server. The real GPS, the voice, recording in the background and the real server for speed limits have not been tried |
| Navigation of V1.5.19 (build 54) | **Not done on an iPhone yet**. Tested on Linux with a simulated map service. Apple Maps itself, the map on screen and the question for the location cannot be tested there |
| Build and use of V1.5.18 (build 53) on an iPhone | **Not done yet**. The screens are only checked for errors in the code |
| Build and use of V1.5.17 (build 52) on an iPhone | **Not done yet**. #110 to #115 were reproduced on the code of V1.5.16 and are tested on Linux with a simulated car only |
| Package manifest in iOS mode | Resolves to two library products: the app and the extension for widgets and the Live Activity |
| Type check of the interface on Linux | Passes, but against hand-written stand-ins for SwiftUI, UIKit, CoreBluetooth, ActivityKit and WidgetKit |
| Attribution and brand on GitHub | Checked on every push to `main` and every pull request since V1.5.9; the results are under [Actions](https://github.com/JeffBSystems/bosvoro-garage/actions) |
| Exchange rates | The real files of the European Central Bank and currency-api of December 24 and 26, 2026 were read on Linux: 29 and 151 of the 152 currencies of the app, with less than 3% difference between the two. On December 27, 2026 the first answer of the bank took 10 to 29 seconds from a server, and the same question again about half a second. In the app on an iPhone the rate was there "almost at once", as reported by the owner |
| OBD2 with a real adapter and car | **Started** on December 29, 2026, by the owner with V1.5.15: connecting and 99 seconds of live data work with one adapter and one car (1097 questions, all answered, 86 ms on average, 1.4 values per second for each of eight values). V1.5.16 reached 53 values per second with 26 values, and read the codes (there were none). The hardware test, longer use and clearing are **not done**. See [the first result](OBD2-Bluetooth.md#first-result-with-a-real-adapter) |
| OBD2 in a second car, V1.5.20 (build 55) | From a test report that the owner shared on December 30, 2026, iOS 27.3.1. It connects differently from the first car, so it is taken to be another one, one module on CAN 29 bit: 674 seconds of live data with 17 values, 6,517 questions and all answered, 94 ms on average, 53.8 values per second, no lost connection, and 30 seconds in the background. Stored and pending codes were read; permanent codes gave no answer and the VIN could not be read. **Fault found:** fuel trims, timing and throttle position are impossible and were shown without a warning (#139). V1.5.21 warns; that was tested with the bytes from this report, not in the car. Not tested: longer in the background or locked, unplugging, stopping with the engine off, the whole hardware test, another scanner and clearing |
| Compile with the iOS SDK, sign and install | Done by the owner, JeffB Systems, for V1.2 and V1.4.7 on December 26, 2026, and again on December 27 (that build finished with one warning, solved in V1.5.2), with their own xtool and a free Apple ID, including the App Group. The first attempt stopped on the App Group, the second worked. This says nothing yet about how the widgets and the rest work on the iPhone; see the checklist |
| Build and install of V1.5.6 (build 37) | Done by the owner on December 27, 2026, with their own xtool: built without warnings and installed on an iPhone. This says nothing yet about how the app works |
| Build and use of V1.5.7 in the Swift 6 language mode | Built without errors or warnings and installed on an iPhone by the owner with Xtool (build 39, c885f9b, December 27, 2026). Use on the iPhone: partly done, see the checklist. The document scanner and live data in the background (#82) are still open. The first build of the owner with Xtool (build 38, December 27, 2026) stopped with three errors in `LiveActivityDisplay.swift`: a Live Activity may not go to another thread. Build 39 only passes its number. The core and its tests run in that mode on Linux; the interface, widgets and Live Activity are type checked in it against the stand-ins |
| Start on an iPhone | The previous Bosvoro Garage build starts |
| Restore an old backup on an iPhone | Done by the owner with the previous build: a full backup made under an earlier name of the app was restored in Bosvoro Garage and "everything seems to work". No separate list of what was checked |
| Fixes of V1.5.4 on an iPhone | Done by the owner on December 27, 2026: exchange rate, **Add session**, haptic feedback, the button that follows Bluetooth, and turning off the scanner. What is left is in the checklist |
| Fixes of V1.5.5 and V1.5.6 on an iPhone | **Not done** |
| All other functions on an iPhone | **Not confirmed one by one**, see the checklist |
| Live Activity on the Lock Screen and in CarPlay | **Not done**. Tested on Linux with a stand-in: which values, how often, the background and the end |
| Widgets on the Home Screen, the Lock Screen and in CarPlay | **Not done**. Tested on Linux: what is shown on which day, privacy, languages, the shared file and the links. Not how it looks |
| iOS Simulator | **Not done** |

The type check finds mistakes in the app's own code. It does not prove that every Apple API is used correctly, and it cannot show layout problems.

## Core tests

```bash
sudo apt install libsqlite3-dev
Scripts/test.sh --parallel
```

They cover the database and migrations, direct saving, progress, defects, costs, OBD2, maintenance, template, demo data, SQL import and export, backup and restore (including damaged and malicious files) and report contents. They also cover the lock rules, drafts and recovery from a damaged database. They use a separate `.build-host` folder.

`SQLExportTests.swift`, `OBDEvidenceTests.swift` and `DataAccuracyTests.swift` hold the regression tests for issues #9 to #24, fixed in V1.1.1. The faults were reproduced on an unchanged copy of V1.1 first.

`WidgetTests.swift` covers the widgets: counting down, time zones, distance, payments, the chosen car, what must never be on them, and finding the App Group after signing. `LiveWidgetTests.swift` covers the live data widget with the simulated adapter: when it says live, how often it is written, background, stopping and erasing. `LiveDriveTests.swift` covers reconnecting, stopping when the engine is off, and the invented drive from the simulated adapter up to the widget.

`OBDToolsTests.swift` covers connection health, the history file, known adapters, live data reports, available values and the hardware test, all with a simulated adapter. It checks that the hardware test never sends the command to clear, that a simulated test never looks like a real one, that every step can be stopped and has a time limit, and that reports have no names, numbers or mileage.

`AuditFollowUpTests.swift` holds the regression tests for issues #52 to #57 and the follow-up of #41, #42, #47 and #50. The faults of #41, #47, #52, #53 and #55 were reproduced on the unchanged code first; #54, #56 and #57 were in code that only runs on iOS, so their logic was moved to where it can be tested.

`ReliabilityTests.swift` holds the regression tests for V1.5.8 (#82, #84 to #87), with one more in `LiveDriveTests.swift`. All five faults were reproduced on the unchanged code of V1.5.7 first. Failures such as full storage are simulated.

`EraseTests.swift` holds the regression tests for V1.1.2 (issues #16, #26 and #28 to #36), with more in `OBDEvidenceTests.swift` (#12, #37) and `ReminderTests.swift` (#30). The faults of #12, #26, #28, #29, #31, #33, #34 and #36 were reproduced on an unchanged copy of V1.1.1 first; the others follow from the code of that version.

`AuditTests.swift` holds the regression tests from the source audit, and `ErrorHandlingTests.swift` covers failures such as full storage and unreadable data.

`PhoneFeedbackTests.swift` covers what the owner found on an iPhone with V1.5.3 (#69 to #72) and the button that follows Bluetooth: slow and silent sources, saved rates that are too old, broken or from a wrong clock, a refresh while the question is open, turning off the scanner twice or while connecting, and each state of Bluetooth. Layout and vibrations cannot be tested on Linux, so for those it searches the source code for the pattern that went wrong.

`SafeFailureTests.swift` has a regression test for the issues #73 to #77 and for what was left of #59; #62 is in `HardwareEvidenceTests.swift`. All of those failed on V1.5.4. It also has the follow-up of #59 for V1.5.6: a new connection, stopping, disconnecting and a time limit while the car is being checked; the first failed on V1.5.5. For #79 it reads a log off the main thread; the compiler warning itself only shows in a clean build. They cover full storage during a cleanup, another car or no number after connecting again, evidence of deleted tests, Bluetooth that restarts or never gets ready, late discoveries, a connection that drops while a good rate is there, and rates of different days.

`HardwareEvidenceTests.swift` has a regression test for each of the issues #59 to #68; all of them failed on V1.5.2. They cover two cars with one adapter, answers without values, stopping at each moment, log files that are missing or cut off, deleting while the history cannot be read, rates from the future, the confirmed rate, gaps in graphs, and lists and fault codes that could not be read. Everything runs with a simulated adapter.

`ListingImportTests.swift` covers reading an AutoScout24 page, with an invented car in the structure of real pages. `DownloadTests.swift` uses a small local web server for redirects, size limits, parallel downloads and cancelling. `RDWTests.swift` covers plates, RDW answers and filling in the form, with invented cars. `MaintenanceReportTests.swift` checks what is and is not in the maintenance PDF. `DocumentTests.swift` covers receipts, their backup and the APK reminder. `LanguageTests.swift` covers the two languages, the conversion of older inspections and the order of safety backups. `CarRecordTests.swift` covers specifications, tires, own services, the timeline and what is and is not in the sales dossier. `ReminderTests.swift` uses a stand-in for the iOS notification centre. `ExamplePhotoTests.swift` checks that every example photo exists, has a maker and licence, and belongs to an existing check.

`FirstDriveTests.swift` holds the regression tests of #110 to #115, found after the first real drive. Each failed on the code of V1.5.16.
`PollingTests.swift` covers how fast live data asks: the order, that nothing is forgotten, combined questions, damaged answers and several modules, falling back, slowing down, stopping and losing the connection, and that the log keeps every measurement. `BG_SPEED_SECONDS=60 Scripts/test.sh --filter testFasterThanOneByOne` prints the numbers of the speed table; they are simulated.
`OBDTests.swift` covers the OBD2 adapter: reading and refusing answers, connecting, live data, saving, clearing, and losing the connection at the worst moment, all with a simulated adapter.
`OBDLiveDisplayTests.swift` covers live data on the Lock Screen and in CarPlay, with a stand-in for iOS.
`OBDSafetyTests.swift` has a regression test for the findings of the [OBD2 audit](Audits/2-OBD2.md): damaged answers, late and expired commands, several modules, wrong car, unknown engine state, deleted scans, background and privacy.
`Audit4Tests.swift` has a regression test for the findings of the [fourth audit](Audits/4-Modules-Invoices-and-Texts.md) about fuel, invoices, Autodoc, texts and numbers; those about OBD2 are in `OBDSafetyTests.swift`.
`Audit5Tests.swift` does the same for the [fifth audit](Audits/5-Currencies-and-Numbers.md): invoices, numbers and the notes of a scan. The OBD2 tests are in `OBDSafetyTests.swift`, the one about listings in `ListingImportTests.swift`.
`Audit6Tests.swift` does the same for the [sixth audit](Audits/6-Costs-Archive-and-Units.md).
`Audit7Tests.swift` covers #105 and #106: dividing long texts over the pages of a PDF, the space for an attachment, and a scan in which the permanent codes could not be read. The tests of #104 are in `BackupTests.swift`: a missing file with the name of another one, a restore that fails, and files that change after the check. Those of #104 and #106 failed on V1.5.11.
`ExchangeRateTests.swift` covers both lists of exchange rates, rounding, old rates, the second source, stopping and what is sent, against a local server. With `BG_RATES` set to a folder with real files (`bank.csv`, `project.json`), it also reads those and compares them.

`LegalTests.swift` checks that the terms, privacy policy and conditions in the app equal `TERMS.md`, `OBD2-TERMS.md`, `NAVIGATION-TERMS.md`, `PRIVACY.md` and the README, that the scanner is off until every condition is accepted, and that no connection is possible while it is off.
`IssueRegressionTests.swift` has the regression tests of [GitHub Issues](https://github.com/JeffBSystems/bosvoro-garage/issues), by issue number. Each was first run on the unchanged code to show the bug. The OBD2 ones use the simulated adapter. Tests about dates are also worth running with another clock, such as `TZ=Pacific/Auckland`.
`BluetoothTests.swift` runs the Bluetooth code of the app against `Tests/CoreBluetoothFake`, a small stand-in with the names of Apple's framework. It checks the logic of the app, not the behavior of iOS or an adapter.
`BG_LONG_TESTS=300 Scripts/test.sh --filter testLongRealTimeLiveSession` measures live data in real time for that many seconds; without it, this test is skipped.
`MileageTests.swift` covers the mileage history, the current mileage, corrections, distances, the tire history and the upgrade from schema 3.
`PartTests.swift` covers stock, reservations, use in maintenance, editing and deleting without double deduction, and what is private in the PDF.
`ToolTests.swift` covers lending, calibration, warnings and what is private in the PDF.
`ProcedureTests.swift` covers steps, revisions, copies and links of procedures.
`PhoneReportTests.swift` has the regression tests of the reports from an iPhone about V1.5.30: the icon on the map, OBD2 history of two cars, speed limits with a busy server, and the movement of the map (#141 to #144).
`SpokenSearchTests.swift` covers saying a destination, silence, stopping, errors and the language, with simulated words.
`ThirdAuditTests.swift` has the regression tests of the [follow-up audit of V1.5.21](Audits/9-Follow-up-Audit-of-V1.5.21.md): damaged pending changes, an unconfirmed connection, missing pieces of a road and turning speed limits on again.
`SecondAuditTests.swift` has the regression tests of the [second audit of V1.5.21](Audits/8-Second-Audit-of-V1.5.21.md): signing notifications, damaged and split profiles, clock changes, deletions after a restart, gaps in the GPS, late speed limits and the test report.
`DriveTests.swift` covers recording drives, speed limits, records, places, storage, erasing and the voice, with simulated GPS and a local server.
`RouteGuideTests.swift` covers the directions: turns in every language, what is said and when, leaving the route, tunnels, crossings, arrival, the background and the red speed, with a simulated car.
`RoutePlannerTests.swift` covers searching, choosing, late answers, refused location, errors and units of the navigation, with a simulated map service.
`ProjectTests.swift` covers reservations, completion, conversion to maintenance without double counting, deletion and privacy of projects.
`ModificationTests.swift` and `AccidentTests.swift` cover history, single counting of costs and privacy. `testReleasedMigrationsNeverChange` compares every migration with a stored fingerprint.
`TripTests.swift` covers check templates, copies, single defects, facts and privacy of pre-trip checks.
`ExpenseTests.swift` covers fuel calculations, consumption, recurring terms, the cost ledger, filters and privacy.
`ErrorArchitectureTests.swift` and `FaultInjectionTests.swift` let reads, writes, commits, file moves, downloads and notifications fail on purpose; see [Error-Handling.md](Error-Handling.md).
`StabilityTests.swift` and `StabilitySecondRoundTests.swift` have a regression test for every finding of the [stability audit](Audits/1-Stability.md) that can be tested without an iPhone.
`TimelineTests.swift` compares the timeline with the cost ledger and checks that nothing appears twice.
`NotificationTests.swift` covers when each notification comes and goes, and what the sales dossier may contain.
`OldBackupTests.swift` restores backups made by the real code of V0.1.0, V0.2.0 and V0.2.1 (invented data, in `Fixtures`), updates those databases in place and imports their SQL. `WorkflowTests.swift` follows one repair from procedure to maintenance record with backups in between. `LargeDataTests.swift` uses ten years of data for three cars.

`BrandingTests.swift` checks that the old name is only left where it is needed, that the bundle ID and data folder do not change by accident, that old backups and SQL exports can be restored, and that the logo in the app equals the files in `Branding`.
`AttributionTests.swift` checks the copyright, maker credit and brand in the app and the documents, that the credits are visible, that PDF files only carry Bosvoro Garage, and that a failed check never stops the app (#88, reproduced on V1.5.8 first). The PDF files themselves are made by iOS, so on Linux only their texts and the source code are checked; see [NOTICE.md](../NOTICE.md).

`Scripts/check-credits.sh` runs with every build and stops it if "Made by JeffB Systems" is missing in one of the places of `Scripts/credits.txt`. If you moved a screen or file, change its line there.

`PartScanTests.swift` covers barcodes, reading boxes, and parts from an invoice. `PartAuditTests.swift` has a regression test for the findings of the [third audit](Audits/3-Parts-and-Clearing.md) about parts, plus the upgrade from schema 12 to 13. `WorldwideTests.swift` covers other calendars, digits and ways to write amounts. `RegionTests.swift` covers countries, units, currency, amounts in every language, and which Autodoc page belongs to a part. `TranslationTests.swift` checks that every text exists in all languages with the same values and the right plural forms; it cannot tell whether a translation reads well.

`VINReaderTests.swift` covers which part of the text and barcodes in view can be a VIN. `PlateReaderTests.swift` covers which part of the text in view is a license plate, for many countries. The camera and the text recognition of iOS itself are not covered.

Not covered: the interface, downloads from AutoScout24 and the RDW themselves, HTTPS on iOS, camera, photo processing, notifications, the Face ID prompt itself, file pickers and PDF drawing.

## Device checklist

For V1.5.30 there is a [shorter list in a handy order](Device-Test-V1.5.30.md), with a place for the results. This is the full one.

**Start and data**
- [ ] The empty dashboard shows a normal "Add vehicle" button; with a vehicle, all quick actions show icon and text
- [ ] Icon, name and all five tabs are correct
- [x] Install the app and restore a backup made under its earlier name *(previous build, reported by the owner)*
- [ ] The same with the latest build, and check that every vehicle, photo and document is there
- [ ] The new app asks for Bluetooth, camera and notifications itself, and the app lock can be turned on
- [ ] The logo is sharp and readable on the lock screen, the empty dashboard and in Settings > About, in light and dark, and with the largest text
- [ ] "Made by JeffB Systems" and "A Bosvoro Automotive product" are the last lines of lists and scroll along; they never cover a button, field or live value
- [ ] VoiceOver reads the logo once, as "Bosvoro Garage"
- [ ] A PDF has the current logo with BOSVORO GARAGE at the top and Bosvoro Garage at the bottom, without the maker; nothing overlaps, in both languages
- [ ] Load and remove demo data
- [ ] Create, edit, archive and delete a vehicle
- [ ] Paste an AutoScout24 link in a new vehicle; details and photos are filled in and still there after saving
- [ ] The same without internet, and with a link to another site: a clear message, nothing lost
- [ ] Enter a Dutch plate and tap **Look up at RDW**: details and APK date are filled in; also for a saved vehicle
- [ ] Paste a Dutch AutoScout24 link with a plate: the RDW result appears by itself
- [ ] Look up a wrong plate, then the right one: nothing of the first car is left
- [ ] Type a mileage first, then paste a link: the app asks before replacing it; try both answers
- [ ] Paste a link to a second car: after confirming, no details or photos of the first car are left
- [ ] Tap **Stop** during the photos, and close the editor while loading
- [ ] Example photos: small photo next to a check, large cards when expanded, full screen with zoom and swiping
- [ ] Animations run smoothly while scrolling a long chapter, and stay calm with Reduce Motion on
- [ ] Close the app during entry and reopen the editor: the draft is back and the photos can be fetched again

**Inspection**
- [ ] After updating: an inspection you started in Dutch now shows English questions, with all results, notes and photos
- [ ] Start an inspection, tap several statuses quickly, force quit, and find everything back in the same place
- [ ] Enter a measurement, a DOT code, a note and a cost
- [ ] Type an invalid amount in an editor; **Save** is disabled
- [ ] Mark a red flag and see it as critical on the dashboard
- [ ] Create a defect from a Fail; a second tap opens the same defect

**iPhone functions**
- [ ] Take and choose photos; deny camera access and see a clear message
- [ ] Scan a receipt of two pages, and choose a PDF from Files: open, rename and delete it; also in a new maintenance record before saving
- [ ] Documents do not appear among the photos; they are back after restoring a full backup
- [ ] Add receipts to the maintenance PDF: all pages are upright, complete and sharp
- [ ] Set the APK reminder with an APK date 8 days ahead: a notification comes the next morning at 9:00; it disappears after setting it to off
- [ ] After updating, existing vehicles, maintenance and photos are all still there
- [ ] Add one service with several jobs ticked, one of your own and no title; edit it afterwards
- [ ] Create, view and share the maintenance PDF with photos, for all jobs, three chosen jobs and one job; switch off costs, plate and VIN and check that they are gone
- [ ] Create, view and share all three inspection PDFs, including one with 20 or more photos
- [ ] Receive a maintenance reminder, once with the app open and once with it closed
- [ ] Face ID: succeed, cancel, use the passcode, and check that an open sheet and the app switcher show no data

- [ ] Fill in specifications; find them back after closing the app
- [ ] Add a summer and a winter set, type a tread depth of 25 (refused), put the other set on the car and check the kilometers
- [ ] Plan the next tire switch with a reminder
- [ ] Save a service as your own, use it in a new record with one tap, then change the mileage: the next service moves along
- [ ] Open the timeline, filter it and tap each kind of item
- [ ] Create the sales dossier with everything on and with everything off; check that the seller, purchase price and purchase decision are never in it
- [ ] Make each PDF once in Dutch and once in English: headings, parts and page numbers follow the choice

**Costs, archive and footer**
- [ ] Footer: "Made by JeffB Systems" opens GitHub and "A Bosvoro Automotive product" opens the website, each only its own page; also in Arabic, with the largest text and with VoiceOver. On the lock screen both are plain text
- [ ] New maintenance and new diagnostic session: choose another vehicle and the mileage changes; type a mileage first and it stays
- [ ] Archive a vehicle with a recurring expense: the app asks first, the expense ends today and the costs stay
- [ ] Erase all data with the simulated adapter connected: it disconnects and the scanner screen is empty
- [ ] Restore a backup in another currency: the payment reminders use that currency
- [ ] Tap Start twice quickly for a pre-trip check: only one is made
- [ ] An invoice with a price of 1000 or more: read completely, or empty with a warning
- [ ] A known part with another price on the invoice: the switch for the new price appears

**Several currencies and clearing**
- [ ] Settings shows V1.5.30; the changelog shows V1.5.30, V1.5.20, V1.5.19, V1.5.18, V1.5.17, V1.5.16, V1.5.15, V1.5.14, V1.5.13, V1.5.12, V1.5.11, V1.5.10, V1.5.9.2, V1.5.9.1, V1.5.9, V1.5.8, V1.5.7, V1.5.6, V1.5.5, V1.5.4, V1.5.3, V1.5.2, V1.5.1, V1.5, V1.4.8, V1.4.7, V1.4.6, V1.4.5, V1.4.4, V1.4.3, V1.4.2, V1.4.1, V1.4, V1.3, V1.2, V1.1.2, V1.1.1, V1.1, V1.0.3, V1.0.2, V1.0.1, V1.0, V0.2.0 and V0.1.0
- [ ] "Modified version" is not shown anywhere, also not in a PDF
- [ ] An invoice with two currencies: prices without a clear currency are empty and the reason is shown
- [ ] Change the module of a saved fault code: the app refuses to clear and sends nothing. Do this only with a scan you no longer need

**V1.5, first test with the real adapter (December 29 or 30, 2026)**

Connecting and live data were tried on December 29 with V1.5.15; the points below still have to be done completely. Follow [the order of the first test](OBD2-Bluetooth.md#first-test-with-the-real-adapter).

- [ ] Simulated adapter, at home: **Hardware test** runs, everything says simulated, and connecting again is skipped
- [ ] Real adapter: the nine steps of the app, with the result of each in the shared report
- [ ] Lock Screen, one minute in the background, unplugging the adapter, and stopping with the engine off
- [ ] Stop in the middle of a step: it says not tested, and **Read the car** works afterwards
- [ ] Connection health: signal strength appears and the numbers move; the car does not get slower while the screen is open
- [ ] Available values: the list fits the car, and a value that does not work says why
- [ ] Live data report: lowest, highest and duration fit what the screen showed
- [ ] Connection history: a pulled adapter is there as lost, a normal end as disconnected
- [ ] Search again: the adapter is at the top as used before; give it a name, then let the app forget it
- [ ] **Erase all data** (after a backup): history, reports, tests and adapters are gone

**V1.5.30**

- [ ] **Fault code library** on the Diagnostics page of a vehicle: search for a code, a word and a code of a maker, also in airplane mode and in another language. Open a page: causes and checks fit on the screen. A saved result and a new scan lead to the same page
- [ ] The list of addresses opens under the search bar, scrolls, and leaves the map visible. The star and the cross of a chosen address work at the first tap (#140)
- [ ] **Icon on the map**: every icon, color and size, and an own photo. The car points the way you drive
- [ ] Choose the station wagon without the scanner: it is on the map as soon as the page closes, also with a route and during directions. Change the color and size during directions (#141)
- [ ] Two cars, each read and measured with the scanner: the page of each shows only its own results, reports, logs and connections, also after closing the app. Workshop shows both with their names (#142)
- [ ] Drive with speed limits on. Tap the sign after the drive, share the report and compare a few limits with the real signs (#143)
- [ ] Directions through corners, a roundabout and a stop: the map turns with the car, does not jump and stays still at a stop. Drag the map: it stays where you left it until you tap the arrow (#144)
- [ ] The app asks to accept the terms again
- [ ] Navigation is off after the update and shows its own terms. The button stays gray until every point is on; turn one off again and it is gray again
- [ ] Airplane mode: the button is gray and the app says that there is no internet. Back online it works again without leaving the page, and the points are still on. Do the same with airplane mode on before opening the page, with Wi-Fi only, and with mobile data only (#132)
- [ ] **Settings > Navigation** shows the same page and says **On** or **Off**. Turning it off there also removes the map from the Navigation page
- [ ] Only a passenger does the checks while driving. Compare with the signs and another navigation app, and start with a short route that you know
- [ ] Choose a place and tap **Start navigation**: the map follows the car, and the next turn is at the top with the right arrow, street and distance
- [ ] The voice says each turn before you are there, never after it, and in the language of the app. Music gets softer and comes back
- [ ] Drive another way on purpose: within about ten seconds there is a new route
- [ ] Lock the screen or open another app during a route: the voice goes on. After arriving or **Stop**, the location arrow of iOS goes away
- [ ] Move the map: it stays there. Tap the button with the arrow: it follows again. Tap it once more: the whole route
- [ ] Turn off mobile data and leave the route: the app says that it tries again, and the old route stays
- [ ] Arrive: the app says so. **Done** brings back the search bar
- [ ] The two circles are small and easy to read, also in dark mode. Your speed turns red just above the limit
- [ ] Tap the map: the keyboard opens. Type an address and search: the places appear. Tap the map again: the keyboard closes
- [ ] Moving and zooming the map does not open the keyboard
- [ ] Tap the microphone, allow it and say an address: the words appear and the search starts after a short silence
- [ ] Say nothing: listening stops by itself. Tap the microphone again while it listens: it stops without searching
- [ ] Music gets softer or pauses while listening and comes back after it
- [ ] Refuse the microphone: the app explains it, and typing still works
- [ ] First time only: tap the microphone, go to the Home Screen while iOS asks for permission, allow it and return: the orange dot of the microphone stays off (#121)
- [ ] Tap the microphone about ten times quickly: the app keeps working and the last state is right (#121)
- [ ] Get a call while listening: listening stops. After the call the microphone works again (#121)
- [ ] Connect and disconnect a Bluetooth headset or the car while listening: the app explains it or goes on, and music sounds as before (#121)
- [ ] A passenger taps **Stop** while the car drives: no new drive starts at a traffic light. After parking for more than three minutes and driving again, a drive starts by itself (#119)
- [ ] A passenger turns off **Record drives by itself** during such a drive: it stops and is saved (#119)
- [ ] **Erase all data** (after a backup) during a drive: the location arrow of iOS goes away, navigation is off, and no drive or place comes back after a restart (#116, #117)
- [ ] Read the codes twice in one connection: the report shows the result of the last scan (#114)
- [ ] **Settings > App Signing**, installed with Xtool: the date is the same as in the profile that Xtool made, and the time left is right. Do not share a picture of the profile itself: it contains device identifiers
- [ ] The three switches are there under **App Signing** and **Settings > Notifications**. Turning one on asks for permission if that was not done before
- [ ] In the last three days, the Dashboard shows an orange warning, and in the last 24 hours a red one. A tap opens **App Signing**
- [ ] The notifications come 3 days, 24 hours and 6 hours before the date
- [ ] Under the switches the page says how many notifications iOS has planned. Turn notifications off for the app in the iOS Settings and return: the page says that nothing is planned, with a button to the Settings. Turn them on again and return: they are planned (#123, #131)
- [ ] Turn a switch on and off about ten times quickly: the last state stays, also after closing the app (#123)
- [ ] Notifications about maintenance are still there after signing again and after changing these switches (#123)
- [ ] A passenger taps **Stop** just before a long tunnel: no new drive starts after it (#119)
- [ ] Turn off **Show speed limits** while driving and turn it on again: the limit comes back within seconds, without waiting twenty seconds or longer. On a road with changing signs there is a dash (#126, #127)
- [ ] Read the car, read it again and take the adapter out during the second read: the report has no tick at *Fault codes read* and *Values read* for that connection (#130)
- [ ] A passenger taps **Start** while the car already drives: distance and time start at zero (#136)
- [ ] Directions for more than 30 minutes, also through a tunnel: they do not stop while the car drives, and they do stop about half an hour after parking (#138)
- [ ] Turn the location of the app off and on in the iOS Settings during a drive: the speed comes back, or the app says what is wrong (#137)
- [ ] App lock set to *Immediately*: unlock with Face ID and swipe to the Home Screen at the same moment, about ten times. The app switcher never shows data, and the app asks again (#81)
- [ ] Live data for 30 minutes in front and 30 minutes with a locked screen: the log is complete, and scrolling stays smooth (#81)
- [ ] Listen with Siri, a locked screen and an incoming call; music and the voice of the app sound as before after each (#121)
- [ ] Make a backup and install again with Xtool over the app: all data is still there, the new date is shown, and old notifications about the signing are gone

**V1.5.20**

- [ ] The app asks to accept the terms again, and navigation is off until you turn it on again
- [ ] A passenger checks: the speed is close to the dashboard, and the limit is the same as the signs or shows a dash
- [ ] Drive with the app open: recording starts by itself. Switch to Apple Maps: it goes on, and iOS shows that the location is used
- [ ] **Stop** ends the drive; standing still for ten minutes does too. Distance, times and highest speed are right
- [ ] Save home, work and a favorite, close the app and open it again: they are there, just like the recent destinations
- [ ] The voice says the route in the language of the app, and music comes back at the old volume. Turn the voice off: it is quiet
- [ ] After live data with a real car, **Drives and records** shows the highest speed of the scanner
- [ ] **Erase all data** removes drives, places and records, and turns navigation off

**V1.5.19**

- [ ] The app asks to accept the terms again; after that all data is there and the scanner is still on if it was on
- [ ] **Navigation** shows no map until you turn it on
- [ ] Search for a place, choose it, allow the location: the map shows the route, travel time and distance
- [ ] **Open in Apple Maps** (V1.5.19 and V1.5.20: **Start in Apple Maps**) opens Apple Maps with the same destination, by car
- [ ] Refuse the location: the app explains it, and starting in Apple Maps still works
- [ ] Airplane mode: a clear message, and **Try again** works after going online
- [ ] Turn navigation off: the map is gone. **Erase all data** turns it off too

**V1.5.18**

- [ ] The bar shows Dashboard, Vehicles, Navigation, Workshop and Settings, and the names fit in every language
- [ ] **Navigation** says **Soon available**
- [ ] **Workshop > Inspections** opens the list; search, filter, start, open and delete work, and Back returns to Workshop
- [ ] Tap **Active inspections** on the Dashboard and start a new inspection from a vehicle: both open under Workshop
- [ ] Update from V1.5.17 while an inspection is open: the same inspection opens again

**V1.5.17**

- [ ] Turn off safe mode and cancel at Face ID: it stays on. Do it completely: it turns off (#110)
- [ ] Real adapter, engine on: hardware test, step **Live data speed**, about 30 seconds (#111)
- [ ] Real adapter: read the car. If only the permanent codes are missing, the screen says **No stored or pending fault codes** in green, and the test report does not tick **Fault codes read** (#114)
- [ ] Real adapter: unplug it during live data, remove the Live Activity and share the test report. It says that the attempt was stopped, and has the last commands from before the connection was lost (#115)

**V1.5.16**

- [ ] Real adapter, engine on: hardware test, step **Live data speed**. Share the test report: it has the speed one by one, the speed in the chosen mode, and whether combined questions work
- [ ] The same three values next to the dashboard or another scanner: engine speed, vehicle speed and coolant temperature fit, also with Performance
- [ ] Settings > OBD2 scanner > **Live data speed**: try all three modes, each with a new Start. **Connection health** shows the mode, and more or fewer questions per second
- [ ] Gauges with **Smooth gauges** on and off, and with Reduce Motion: the arc moves gently or jumps, the number is the same
- [ ] A value the car does not have shows **Not supported**, and pulling out the adapter turns all gauges to **Not live** or empty
- [ ] Lock the iPhone for ten minutes with live data on: it goes on, and the report shows whether the app slowed down

- [ ] Build with Xtool: no errors and no warnings, and it installs over the version before, with all data
- [ ] Real car: connect ten times, with some time in between. It connects each time (#108). The test report says when the car had to be asked once more
- [ ] While live data runs, open **Hardware test**: it says that live data is still running, **Stop live data** works, and then **Run these checks** can be tapped (#109)
- [ ] Live data with the real adapter, ten minutes on the Home Screen or in CarPlay: write down how often the **widget** changes and whether the **Live Activity** keeps going (#82). The test report says how often iOS was asked

**V1.5.15**

- [ ] Build with Xtool: no errors and no warnings, and it installs over the version before, with all data
- [ ] Simulated adapter > Live data: turn on **Transmission position** and **Current gear**. They change while the simulated car drives
- [x] Real car, parked: share the test report after connecting. It has a line **Raw answer of …** if the car lists `65` or `A4` *(December 29, 2026: this car lists neither)*
- [ ] Real automatic that gives the position, standing still on level ground with the brake pressed: P and N show **P / N**, and D and R show **D / R**
- [ ] A car without these values: they are under **Not supported by this car**, and the scan is not incomplete because of them

**V1.5.14**

- [ ] Build with Xtool: no errors and no warnings, and it installs over the version before, with all data
- [ ] After the update **Settings > OBD2 scanner** shows **Safe mode**, and it is on
- [ ] Simulated adapter: read the car. **Clear fault codes** is grey, with the reason below it
- [ ] Turn safe mode off: the app asks twice. Cancel at the first and at the second question: it stays on both times
- [ ] With the app lock on: after the second question Face ID follows. Cancel Face ID: safe mode stays on, with the reason. With the app lock off there is no Face ID
- [ ] With safe mode off, clearing works with the simulated adapter. Turn it on again: that works right away, without a question
- [ ] Close and open the app: the choice is still there. Turn the scanner off and on: safe mode is on again

**V1.5.13**

- [ ] Build with Xtool: no errors and no warnings, and it installs over the version before, with all data
- [ ] Create a PDF of an inspection, the maintenance, the sales dossier and the costs: below **View PDF** and **Share or save PDF** is **Regenerate PDF**
- [ ] Change the language or turn photos off: **View PDF** and **Share or save PDF** disappear, and a text says that the settings changed. Tap **Regenerate PDF**: the new PDF has the new settings
- [ ] Turn on private details, create the PDF, turn them off and regenerate it: they are gone

**V1.5.12**

- [ ] Build with Xtool: no errors and no warnings, and it installs over the version before, with all data
- [ ] Plan maintenance with a title of several hundred words, and make the maintenance PDF: the whole title is there, over more pages if needed, with the dates next to it. Also in Arabic (#105)
- [ ] Add a photo and a document with a very long title, and make a PDF with attachments: the title is complete, and each attachment is large enough to read (#105)
- [ ] Make a full backup and restore it: the photos are with the right records (#104)
- [ ] Import an SQL export of the same garage: the photos on the iPhone are still there (#104)
- [ ] Only if it happens with a real car: when the permanent codes could not be read, the result does not say that there are no fault codes (#106)

**V1.5.11**

- [ ] Build with Xtool: no errors and no warnings, and it installs over the version before, with all data
- [ ] Settings > About and the footers show "Made by JeffB Systems", without "Modified version" or "Unverified version", and a tap opens the new GitHub page *(About: reported as working by the owner, December 27, 2026; the footers and the tap were not reported separately)*

**V1.5.10**

- [ ] Build with Xtool: no errors and no warnings, and it installs over the version before
- [ ] Add maintenance, choose several large photos and look at **Save**: it only works when all photos are there. They are all there after saving. Do the same with a scan (#98)
- [ ] In Dutch, open a project task with a warning and a specification: each is shown once (#99)
- [ ] Filter the inspections on completed, go to the Dashboard and tap **Active inspections**: the active ones are shown (#100)
- [ ] In Dutch, the quick action for the OBD2 scanner and the text below the button of an inspection report are Dutch (#101)
- [ ] Give a procedure safety precautions of more than one page and make the PDF: the whole text is there (#102)

**V1.5.9.2**

- [ ] Build with Xtool: no errors and no warnings, and it installs over the version before
- [ ] Give a tool a maintenance event with a note, and make the tool report without private details: the note is not in it. With private details it is (#90)
- [ ] Make a defect with a name of at least 40 lines, mark it as critical, and make the inspection report: the result is next to the first line of the name, also in Arabic (#91)
- [ ] Make two different reports of the same inspection, and view and share both (#96)
- [ ] Refill twice on one day with a refill without a mileage in between: the fuel use counts all of it (#92)
- [ ] Verify a mileage, change it where it came from, and look at the mileage history: it is no longer verified. Correct a mileage in the history and choose **Verified** there: it stays verified (#93)
- [ ] Clear the mileage of a car that has a history: the last reading comes back (#94)
- [ ] Real adapter: the hardware test passes the step for the log file (#62)

**V1.5.9.1**

- [ ] Build with Xtool: no errors and no warnings, and it installs over the version before
- [ ] Make each of these and look at the top of every page: inspection report (three kinds), maintenance report, sales dossier, and a report of costs, mileage, parts and tools. The logo is the one of the app, sharp and not stretched, and nothing overlaps (#89). Partly done: the new logo is on every page of the reports that were made *(build 43, December 27, 2026, reported by the owner)*
- [ ] The same in Arabic, and for a report of more pages with photos and an added PDF
- [ ] The properties of these files still show no author and no maker

**V1.5.9**

- [ ] Build with Xtool: no errors and no warnings
- [x] Settings > About shows the logo, "Made by JeffB Systems" and "A Bosvoro Automotive product", and **not** "Modified version" or "Unverified version" *(build 43, December 27, 2026, reported by the owner)*
- [ ] Make an inspection report, a maintenance report, a sales dossier and one other report, and share each: only Bosvoro Garage at the top and bottom
- [ ] The same for a scanned document. On a computer, the properties of these files show no author and no maker

**V1.5.8**

Make a full backup first.

- [ ] Build with Xtool: no errors and no warnings
- [x] Installing over V1.5.7 keeps your vehicles and photos, and the Home Screen widgets still show the right data (#84) *(build 43, December 27, 2026, reported by the owner)*. Installed over a later version
- [ ] Settings > Widgets shows no warning about an App Group
- [ ] Make a report, and import a PDF invoice and a document (#85, #87)
- [ ] Import a full backup, and an SQL file
- [ ] Look up an exchange rate, then **Erase all data**: the first screen says that it worked (#86)
- [ ] Simulated adapter: go to the Home Screen and watch the widget for three minutes, then disconnect: it no longer says live (#82). Partly done: the three minutes were good, disconnecting is still open *(build 43, December 27, 2026, reported by the owner)*

**V1.5.7, Swift 6**

Swift 6 also checks while the app runs: if iOS calls the app on an unexpected thread, the app stops. So try what iOS itself calls:

- [x] Build with Xtool: no errors and no warnings *(build 39, December 27, 2026, build output of the owner)*
- [x] Start the app; vehicles and photos are still there *(build 39, December 27, 2026, reported by the owner)*
- [x] Scan a license plate or VIN, with the flashlight on and off *(build 39, December 27, 2026, reported by the owner)*
- [ ] Scan a barcode
- [ ] Take a photo, scan a document, and open and share a PDF
- [ ] Face ID or passcode, if it is on
- [x] A reminder arrives *(build 39, December 27, 2026, reported by the owner)*. Not said: with the app open, closed, or both
- [x] Look up a license plate, an AutoScout24 link and an exchange rate *(build 39, December 27, 2026, reported by the owner)*
- [ ] Make a full backup and check it
- [x] Widgets on the Home Screen show the right data *(build 39, December 27, 2026, reported by the owner)*. Except live data, see below
- [x] Search for an adapter, tap **Stop**, and turn Bluetooth off and on during a search *(build 39, December 27, 2026, reported by the owner)*
- [ ] Simulated adapter: live data, also a minute in the background, and the Live Activity. **Problem found:** live data on the Home Screen stopped updating after leaving the app (#82). Build 40 has a fix to check: go to the Home Screen and watch the widget for three minutes
- [ ] Real adapter: connect, live data, unplug the adapter, connect again

**V1.5.6**

- [x] Build with Xtool: no warning about `OBDLiveLog.swift` (#79) *(V1.5.6, December 27, 2026, build output of the owner)*
- [ ] With the adapter in the car: start **Disconnect and connect again** and tap **Stop** while it connects. The step is not passed, and connecting and testing again works (#59)

**V1.5.5**

- [ ] Search for an adapter, tap **Stop**: the search ends at once, and searching again works (#75)
- [ ] Delete the app or reset its Bluetooth permission, then search: while iOS asks for permission there is no error message, also after a minute (#75)
- [ ] Turn Bluetooth off and on during a search: the list becomes empty, with a clear message, and a new search finds the adapter again (#75)
- [ ] With the adapter in the car: the hardware test step **Disconnect and connect again** passes, in the same test (#59)
- [ ] The step **Log file** passes after **Live data for 30 seconds** (#62)
- [ ] Settings > Currency, from USD to GBP: a rate with one date and one source (#77)

**V1.5.4**

- [x] Settings > Currency: the rate is there almost at once (#69) *(V1.5.4, December 27, 2026, reported by the owner)*
- [ ] The same on mobile data and in airplane mode. Without a saved rate and without internet: a message soon, and your own rate can be entered
- [x] OBD2 diagnostics of a vehicle without sessions: a wide blue button **Add session** with a plus, which opens a new session (#70) *(V1.5.4, December 27, 2026, reported by the owner)*
- [ ] The same button with large text and in light mode, and the buttons under Tires and Specifications
- [x] Settings > OBD2 scanner > Turn off the scanner: **Cancel** changes nothing, **Turn off** turns it off. After turning it on again, saved scans and reports are still there (#71) *(V1.5.4, December 27, 2026, reported by the owner)*
- [ ] The same while a real adapter is connected: it disconnects, and the known adapter is still there afterwards
- [x] Haptic feedback off: no vibration with switches, checkboxes and buttons. On again: the vibrations are back (#72) *(V1.5.4, December 27, 2026, reported by the owner)*
- [ ] The switches with haptic feedback off: in light mode, in Arabic and with VoiceOver
- [x] OBD2 scanner with Bluetooth off, also in airplane mode: the search button is grey, with the reason, and comes back by itself when Bluetooth is on. The simulated adapter keeps working *(V1.5.4, December 27, 2026, reported by the owner)*
- [ ] Refuse Bluetooth for the app in the iPhone settings: grey, with where to allow it
- [ ] Turn Bluetooth off during a connection with a real adapter: a clear message, and connecting works after turning it on

**V1.5.3**

- [ ] Hardware test, then disconnect and connect again: the first results are under **Earlier tests**, and a new test starts empty. With a second car, if one is there: the same
- [ ] One minute in the background: the result shows the number of measurements and the longest gap
- [ ] Tap **Stop** during *Disconnect and connect again*: the adapter stays disconnected and the step says not tested
- [ ] *Fault codes* says it if the car does not support permanent codes; *Available values* fits what the report says about lists that were not read
- [x] Settings > Currency: the button to convert is off while the rate is being looked up, and the question shows the rate that is used. Choose Cancel, or make a full backup first (#65) *(V1.5.3, reported by the owner)*

**V1.5.2**

- [ ] After the update the scanner is off. Settings > OBD2 scanner shows the new OBD2 scanner terms; it only turns on after each point is confirmed. Saved scans and reports are still there
- [ ] The same terms open from Settings, next to the terms of use, and are complete in your language

**V1.5.1**

- [ ] After the update the app asks to accept the terms once more; the data and the OBD2 switch are unchanged
- [ ] Settings > Currency > dollar: the rate appears by itself with the European Central Bank and a date, and fits what a bank or search engine says. Cancel changes nothing
- [ ] The same with the ruble or dirham: the source is currency-api
- [ ] Airplane mode: a clear message, and a rate typed by hand still works. Typing while the rate is being looked up: your own rate stays
- [ ] Open Autodoc and accept its cookies, then **Erase all data** (after a backup): Autodoc asks about cookies again

**V1.4.8**

- [ ] Make a full backup. Settings > Currency > another one, rate 2: the example is right, and every amount in the app doubles, also totals, the chart, payments and the widgets. Restoring the backup gives the old amounts and currency back
- [ ] Only change the symbol: the numbers stay the same
- [ ] Cancel: nothing changes, and Settings still shows the old currency

**V1.4.7**

- [ ] **Real adapter (#52):** choose only coolant temperature, turn off Lock Screen and widgets, engine off: live data stops after about ten minutes
- [ ] **Real adapter (#53):** tap Connect and then Disconnect right away, several times: it stays disconnected
- [ ] **Real adapter (#50, #56):** after 15 minutes in another app and 15 minutes locked, the test report has "Live data events"
- [x] Open each scanner and close it right away, ten times: the green camera dot of iOS goes off and no message appears later (#54) *(V1.4.7, reported by the owner)*
- [x] Turn on the light in each scanner and close it with Cancel, by choosing and by going to the Home Screen: the light goes off (#57) *(V1.4.7, reported by the owner)*
- [ ] The flashlight button still appears in all three scanners (#57)
- [ ] Erase all data still works and nothing is reported afterwards (#55)

**V1.4.6 and V1.4.5**

- [x] Flashlight on when scanning a license plate, a VIN and a part: the camera no longer freezes (#51) *(V1.4.6, reported by the owner)*
- [ ] The light goes off after choosing or Cancel
- [ ] Light on, then to the Home Screen and back: the button shows what the light really does
- [ ] The flash button of iOS is there when taking a photo and scanning a receipt

**V1.4.4**

- [ ] Edit vehicle > camera button next to VIN: the number is read behind the windshield, on the sticker in the door and on the registration document, and every character is right
- [ ] Without access to the camera the reason is shown, and typing still works
- [ ] Scanning a license plate still works as before

**V1.4.3**

- [ ] **Real adapter, engine on (#50):** start live data, open a navigation app for 15 minutes and lock the iPhone for 15 minutes. The Live Activity keeps changing. Then share the test report: it says whether iOS paused the app
- [ ] **Real adapter (#50):** with live data running and the iPhone locked, switch the engine off and on again. The values come back by themselves
- [ ] **Real adapter (#50):** iPhone locked, unplug the adapter for two minutes and plug it in again. The values come back by themselves

**V1.4.2**

- [ ] **Real adapter, engine off, ignition on (#41):** unplug the adapter for 20 seconds after about eight minutes of live data. It still stops about ten minutes after the start, not later. If the car gives no engine speed: it stops after one hour
- [ ] **Real adapter (#42):** unplug it during live data and wait. After five minutes the app stops trying. Plug it in after that: it does not connect by itself
- [ ] **Real adapter (#43):** lock the iPhone, unplug the adapter and swipe the Live Activity away. Plug it in again: the app stays disconnected
- [ ] **(#44)** Live data widget on the Home Screen: turn widgets off during live data, unplug the adapter for 20 seconds and let it reconnect. The widget stays empty
- [ ] **(#45)** Turn off payments, and then all widgets: every widget on the Home Screen and the Lock Screen follows
- [ ] **Two cars (#47):** during live data move the adapter to another car within five minutes. Live data stops and says why. With one car: the lowest and highest values stay after reconnecting, or the app says why not

**V1.4.1 and V1.4**

- [ ] Settings > Widgets > Live values > Reset to default: the four standard values are back, and the widget shows them after the next Start
- [ ] Simulated adapter: engine speed, speed and temperatures change together in the app, on the Lock Screen and in the Dynamic Island
- [ ] Start the demo and go to the Home Screen: the Live data widget keeps changing for about ten minutes, and then says when the last value was. How often it really changes is written down
- [ ] Open another screen while live data runs: it goes on, the Dashboard shows it, and Stop there works
- [ ] **Real adapter, parked with the engine on:** lock the iPhone for 15 minutes. The Live Activity keeps changing
- [ ] **Real adapter:** unplug it for 20 seconds during live data, with the app open and with the iPhone locked. It goes on by itself, and Stop works while it is trying
- [ ] **Real adapter:** engine off, ignition on. Live data stops after ten minutes, or earlier if the car no longer answers
- [ ] A passenger checks one longer drive: no gaps, and the battery use of the iPhone is written down
- [ ] Swipe the app away during live data: the Live Activity says "Not live" and disappears the next time the app opens

**V1.3**

- [ ] Installing over V1.2 works, and widgets that were already there keep working
- [ ] Live data, At hand and Quick buttons are in the list of widgets, with their names in the language of the app
- [ ] With the simulated adapter: start live data. The widget shows the values and "Live"; after stopping it shows the time instead
- [ ] While live data runs, force the app to close: after about 20 seconds the widget no longer says "Live"
- [ ] The gauges and texts of the medium widget are readable, also in dark mode, with tinted icons and in Arabic
- [ ] At hand shows the tire pressure and oil of the chosen car. A change in the specifications follows
- [ ] Each quick button opens the right screen, also if the app was closed or locked. The scanner button does not stop live data that is running
- [ ] Settings > Widgets off: all widgets are empty, also Live data. Erase all data (after a full backup) does the same
- [ ] CarPlay: iPhone Settings > General > CarPlay > your car > Widgets lists the small widgets, and they are readable on the screen of the car. **Look only while parked**
- [ ] Real adapter and car: Live data shows the same values as the app, and how often it updates with the app open, locked and in CarPlay is written down

**V1.2**

- [ ] Building, signing with the App Group and installing over V1.1.2 works, and all your data is still there
- [ ] Settings > Widgets shows no warning about an App Group
- [ ] Hold the Home Screen > Edit > Add Widget > Bosvoro Garage: Next up, Coming up and One car are there, in every size, with their names in the language of the app
- [ ] The widgets show the right car, what is due and the right number of days, also in dark mode and with tinted or clear icons
- [ ] Change an APK date in the app: the widgets follow within a few seconds. Change the mileage: a limit in distance follows
- [ ] The number of days goes down after midnight without opening the app
- [ ] Tap Next up, a line in Coming up and One car: the right car opens, also if the app was closed or locked
- [ ] Lock Screen: the line, the circle and the card are readable, also while the iPhone is locked
- [ ] Settings > Widgets: turning off, hiding payments and another car show on the widgets
- [ ] Another language, also Arabic: the texts and the direction follow
- [ ] Restart the iPhone and look before unlocking, and after: no wrong data
- [ ] Erase all data (after a full backup): the widgets no longer show a car
- [ ] The Live Activity of the OBD2 scanner still works

**V1.1.2**
- [ ] Make a full backup first, then install over V1.1.1: everything is still there
- [x] Wait for a maintenance notification and leave it in Notification Center. Erase all data: it disappears, and no other one comes *(V1.4.7, reported by the owner)*
- [ ] Erase all data: the first screen says that it worked. Only if something was left: the message stays through language and terms and after a restart, with **Try again** and **Later**
- [ ] Cause an error with a window open, for example delete a recurring payment while storage is full: the message appears in that window, once, and after OK it does not come back when the window closes
- [ ] Restore a backup in another currency: the amounts have that currency at once
- [ ] Type `€5` in an app that uses dollars: Save is off and the field says which currency to use
- [ ] Import a large backup from iCloud Drive and tap Cancel while it is being fetched: it stops within a moment
- [ ] Live data for five minutes: no message about the log, and the file is complete. **With the real adapter**

**V1.1.1**
- [ ] Make a full backup first, then install over V1.1: vehicles, costs, recurring payments, settings and scans are all still there
- [ ] Export as SQL and import it again: the preview has the same numbers of records. Cut off the last part of a copy: the app refuses it and changes nothing
- [ ] Start a large backup and tap Cancel: it stops within a moment and there is no new file
- [ ] Paste `12.5` and `-12000` as a mileage: the text stays, the field explains what is possible and Save is off. The same in the start of an inspection, a pre-trip check, the correction of a reading and saving a scan
- [ ] Paste `1€2` as an amount: Save is off
- [ ] New vehicle: type a wrong mileage at purchase, then remove the purchase date: Save works again
- [ ] A recurring payment on the 31st: change the amount in a short month; the list goes back to the 31st after it
- [ ] Set the iPhone from Amsterdam to New York and open the app: expenses, maintenance and the inspection date keep their day
- [ ] Erase all data: the live data logs and the error log are empty
- [ ] Two searches for an adapter after each other: the adapter is in the list both times. **With the real adapter**
- [ ] Read the car, save the scan and look at the freeze frame of every module. **With the real adapter and car.** Do not clear codes just to test this

**V1.0.2**
- [ ] First start: language first, then the terms in that language. **Accept and continue** only works after switching on the agreement
- [ ] Update from an older version: the terms appear once, and all data is still there afterwards
- [ ] Close the app without accepting: the terms are back at the next start
- [ ] The scanner is off: no button on the dashboard, and Workshop and a vehicle show that it is off, also with the simulated adapter
- [ ] Settings > OBD2 scanner: turning on only works after every condition; turning off disconnects the adapter
- [ ] Erase all data: the terms are asked again and the scanner is off
- [ ] Terms and privacy policy look like the changelog, start with every card open, and each card closes and opens
- [ ] Terms, privacy policy and conditions with the largest text, in Arabic and with VoiceOver

**V1.0.1**
- [ ] Install over V1.0: vehicles, stock, expenses and saved scans are all still there
- [ ] Change the unit of a part with stock: a warning appears, Save is off, and the button puts the old unit back
- [ ] An invoice with a dash or minus before the amount: the line is under "Left out" with the reason
- [ ] Type `12.50,00` as an amount: Save is off
- [ ] Save a scan with the adapter, edit the session and open it again: "Original scan" still shows what was read
- [ ] Set the iPhone to the time zone of Honolulu and back: recurring payments keep their day, in the list, the editor and the reminder *(V1.4.7: the dates stay the same after another time zone, reported by the owner; not yet each place on its own)*
- [ ] Restore a backup of V1.0

**Autodoc, lock and units**
- [ ] Open a part on Autodoc: the right product is recognized or can be confirmed; a product with yours only as a recommendation is not recognized; switching product inside the page works
- [ ] Change the language with the app lock on: no new Face ID; leave the app and return: it still locks
- [ ] Erase all data: the first screen says that it worked
- [ ] Edit the notes of an incomplete scan: it is still marked as incomplete
- [ ] Units US: change petrol to electricity and back while entering a refill; the numbers on the screen stay the same

**Languages, countries and units**
- [ ] First start and first start after the update: language, country and units are asked once, and the text follows the chosen language right away
- [ ] Go through every tab in each language: nothing is cut off; Arabic runs from right to left, also in a PDF
- [ ] Units UK and US: enter a mileage and a refill, switch to metric and back; the numbers stay right
- [ ] Country Germany: no RDW lookup, and the inspection is called HU; country Netherlands: both as before
- [ ] Restore an old backup: amounts are still in euros

**OBD2 (Beta)**
- [ ] Vehicle > Read car with OBD2 adapter (Beta) > Try with a simulated adapter: read and live data work, and clearing too with safe mode off; nothing can be saved
- [ ] Workshop > OBD2 scanner (Beta) without any vehicle: read and live data work; a vehicle can be added or chosen afterwards
- [ ] New vehicle > camera button: read a Dutch, a foreign and a square license plate, in daylight and in the dark; refuse the camera permission once
- [ ] Read a car, go to Live data and back: a typed mileage is still there
- [ ] Read again without saving: the app asks first
- [ ] Open another vehicle while connected: the app says which vehicle the adapter is connected for
- [ ] Live data > Lock Screen and CarPlay, with the simulated adapter: choose values, press Start, lock the iPhone. The values change on the Lock Screen and in the Dynamic Island for five minutes
- [ ] The same with a real adapter, for fifteen minutes, with the screen off. The live data log has no gaps
- [ ] The same in a car with CarPlay: the values are on the CarPlay Dashboard and readable at a glance
- [ ] Remove the Live Activity from the Lock Screen: live data stops. Pull out the adapter: it says "Stopped" and shows no numbers
- [ ] Force-quit the app during live data: within about 12 seconds the Lock Screen shows "Not live" and no numbers; it is gone after opening the app again
- [ ] Turn off Live Activities for the app in iOS: a clear message, and live data works on the screen
- [ ] The complete list for the real adapter in [OBD2 with Bluetooth](OBD2-Bluetooth.md#from-beta-to-final)

**Workshop, mileage and costs**
- [ ] After updating: every car still has the same mileage; the mounted tires are in Mileage history
- [ ] Mileage history: add maintenance with a higher mileage, correct it, delete it; the current mileage follows each time
- [ ] Enter a reading that is 100.000 km too high: it is marked **Please check** and does not change the current mileage until you verify it
- [ ] Mileage charts per month and year are readable in light and dark and with the largest text
- [ ] Create the mileage PDF in both languages
- [ ] Workshop tab: every row opens, and Maintenance from a vehicle opens the right car
- [ ] Add a part with 4,5 L in stock, use 1,5 L in maintenance, change that to 2 L, then delete the record: the stock is right after every step
- [ ] Use more than there is in stock: saving is refused with a clear message
- [ ] Low stock is marked in the list and in Workshop
- [ ] Parts PDF with and without prices
- [ ] Scan an oil filter box and an oil bottle: the barcode, article number and brand are right; scan the same box again and the saved part opens
- [ ] Scan from the form of an existing part: typed details stay, scanned codes are replaced
- [ ] Search on Autodoc by EAN, by an article number with a space or slash, and by OEM number: the website opens inside the app and shows the results
- [ ] Open the right product: the Autodoc number is filled in and works in the Autodoc app. Open another product: the app only offers "Use number"
- [ ] Add parts from a real invoice (PDF with text) and compare every line; import a scanned PDF and a PDF with a password: a clear message
- [ ] Scan two boxes after each other, and two next to each other: the app asks if it is the same box, or asks for one box, and never mixes brand, number and barcode
- [ ] Scan a known part without a barcode: "Open and save this barcode with it" saves it
- [ ] Give a new part the barcode of another part: the warning appears, and saving needs a choice
- [ ] Add the same invoice twice: the app warns and asks before adding it again
- [ ] An invoice with a return line and a credit note: nothing of it is added, and "Left out" shows the line
- [ ] Type a wrong price in an invoice line and switch the line off, or remove a used part with a wrong amount: Save works again
- [ ] An invoice of more than 30 pages: the app says which pages were not read
- [ ] Changelog and Licenses in light, dark and the largest text size, and with VoiceOver
- [ ] Add a tool, lend it out with a return date in the past: the list shows it in red; mark it as returned
- [ ] Add a calibration with a next date and find it in the history
- [ ] Tools PDF: loans, prices and serial numbers only appear with private details on
- [ ] Make a procedure of three steps, change the order by dragging and with the menu, add a photo to a step
- [ ] Change a step: a new revision appears and the old one can still be read
- [ ] Procedure PDF: warnings and steps are complete and in order
- [ ] Start a project from a procedure, reserve the parts, tick off tasks, complete it and add it to the maintenance history; stock and costs change once
- [ ] Drag tasks into another order and use the menu to move them
- [ ] Project photos: before, during and after each keep their own photos
- [ ] Learning project: no button to add it to the maintenance history
- [ ] Modification: plan one, install it, remove it; it stays under Removed and both mileages are in the mileage history
- [ ] Accident without an exact date; then one with a date and time
- [ ] Link an accident to a project: the costs are counted once
- [ ] Accident PDF without private details: no location, insurer, claim number, other vehicles or costs
- [ ] Pre-trip quick check: start, set a few results, close the app halfway and continue; nothing is lost
- [ ] Fail a critical check: a clear warning appears; record the defect twice, there is still one
- [ ] Duplicate a template, change it, mark it as favorite; it is at the top when you start
- [ ] Refill: enter liters and price, then the total appears; enter three amounts that do not match and read the message
- [ ] Two complete refills with mileage: the consumption appears; add a partial one in between
- [ ] Recurring insurance started last year: the totals include it; change the amount and check that the past stays the same
- [ ] Cost overview: change period and category, touch a bar in the chart, compare with the list
- [ ] Cost PDF of one month, with and without all payments
- [ ] Timeline: filter on type and on a date range; every row opens the right screen
- [ ] Dashboard: complete a project and mark a payment as paid; both disappear from it
- [ ] Vehicle page: every link in Checks, Work and History and costs opens, also with large text
- [ ] Sales dossier with mileage, accidents, modifications and projects on: no costs, insurer or personal notes; with accidents off a warning appears
- [ ] Choose a PDF with more than 200 pages and a damaged PDF: both are refused with a clear message
- [ ] Notifications screen: switch a type on for the first time (iOS asks for permission), refuse once and read the message
- [ ] Add an expense to pay tomorrow and get a notification at 9:00; mark another one as paid and get none
- [ ] Leave the app open overnight and open it again: upcoming payments and recent activity are up to date
- [ ] Delete a vehicle with projects, refills and parts used: the question names them, and the stock stays right
- [ ] Give a car the label "Sister": it appears in the list, the filter finds it, and Costs of all vehicles can show only that car or only cars without a label

**Backup**
- [ ] Make a full backup, change something, restore it and check photos
- [ ] Export and import SQL
- [ ] Turn off the iPhone passcode with the lock on; the app stays locked and explains why
- [ ] Try a random ZIP; it is refused and nothing changes
- [ ] Install an update over the app; the data is still there

**Display**
- [ ] Light and dark, largest text size, VoiceOver, Reduce Transparency
- [ ] Everything except the AutoScout24 link and the RDW lookup works in airplane mode
- [ ] Change the amount of a recurring expense that already ended: the total does not change
- [ ] Delete maintenance, a project and a modification with used parts: both choices appear, and the stock follows your choice
- [ ] Cost per kilometer of a month without a reading on the first and last day: marked as estimated, with the days it was measured over
- [ ] Enter 11 labels: a red message appears and saving is refused; nothing disappears
- [ ] Enter a refill with a mileage that is too low: the statistics name one reading that was left out
- [ ] Costs → All costs in this selection → a cost → back returns to the list; repeat after restarting the app
- [ ] Costs of all vehicles: choose a category, then a label without it: all costs of that label appear
- [ ] Cost PDF with a category chosen: only that category
- [ ] Set the last payment of a recurring expense to a date in the past: the total does not change; with *Also correct earlier payments* it does
- [ ] Delete a recurring expense with unpaid payments: both choices appear and do what they say
- [ ] Complete a project on a date before its start: a clear message, and the project stays open
- [ ] Cancelled project: no button to reserve or use parts
- [ ] Part that was used in deleted maintenance: only Archive is offered, with the explanation
- [ ] Dutch PDF: *Voertuiginspectie en onderhoud* above every page

**Errors and recovery**
- [ ] Settings › Diagnostics & Error Log: opens, filters and search work, copy and share work, clear asks first
- [ ] Look up a plate in airplane mode: a message about the connection, and what you typed is still there
- [ ] Refuse notifications, then choose a reminder: the message says where to allow them; allow them and reopen the app: the notification arrives
- [ ] Start a full backup with many photos and tap Cancel: the message disappears, no file is offered, and a new backup works
- [ ] Start a backup and put the app in the background; return: finished or a clear error, never busy forever
- [ ] Add ten photos including one that is only in iCloud, without internet: the numbers are right and *Try the remaining* adds only the missing ones
- [ ] Add a PDF with a password: a message that reports cannot show it
- [ ] Restore a backup: afterwards all screens show the restored data
- [ ] Nearly full iPhone: make a backup and a PDF; clear messages, and the old backup still works
- [ ] Face ID: cancel, fail five times, switch apps during the prompt, and lock with a sheet and a PDF open; nothing is visible until you unlock
- [ ] Erase all data: the error log is empty afterwards
- [ ] A long error message with the largest text size and with VoiceOver: readable, and the button can be reached
