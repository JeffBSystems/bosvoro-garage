# Audit 2: stability, safety and OBD2

Reference: commit `2babed1` with 344 tests. The findings BG-064 to BG-086 were given; each was checked on the old code before anything changed. BG-087 to BG-108 were found during this audit.

> Everything here was tested on Linux with a simulated car and a stand-in for CoreBluetooth. **No real Bluetooth, adapter, car, iPhone or iOS build was used.** OBD2 stays in beta.

## Results

| Check | Result |
| --- | --- |
| Given findings | 23 confirmed, 0 rejected (BG-075 and BG-085 by reading the source, the others by running the old code) |
| Extra findings | 22: most from the bug hunt on the same commit, partly by running the old code and partly by reading; BG-107 and BG-108 came up while testing this work |
| Severity | High 15, Medium 24, Low 6 |
| Fixed | 45 of 45 in the code; limits are listed for each finding |
| Tests on Linux | 408 of 409 pass (was 344); one of them runs only on request, see below |
| Same tests in Amsterdam, Auckland and Los Angeles | Pass |
| Live data in real time, simulated | 5 minutes: pass, 2,986 samples for each of 3 values, longest gap 0.1 s. 20 minutes: pass, 11,939 to 11,940 samples for each value, longest gap 0.1 s |
| Live data for 5 minutes and 3 hours with calculated time | Pass; memory does not grow |
| BG-001 to BG-063 | All 70 regression tests that the [earlier audit](1-Stability.md) names still exist and pass |
| Type check of the screens | Passes against stand-ins for Apple's frameworks, not the iOS SDK |
| Database | Schema stays at 12, no migration and no backup format changed. The tests with backups of V0.1.0, V0.2.0 and V0.2.1 pass, and a scan survives backup and restore |

## Existing tests that changed

No test was removed. These expected the old, unsafe behavior or an incomplete simulated car:

- The OBD2 session tests save for real instead of only setting a marker, and use a vehicle with the matching VIN
- The simulated second module now also answers services 04, 07 and 0A and the second list of values, as a real module does
- "Refused" now needs a refusal of both modules; a refusal of only one was added as an extra case with the result "unconfirmed"
- `testChoicesAndTitle` no longer depends on chance (BG-108)

## Safety

Every command is an `OBDRequest`. It can only be made from a command that `OBDCommand.isAllowed` accepts, and the transport accepts nothing else. The only other thing that is sent is a single space, which interrupts the adapter.

| Allowed | Not possible |
| --- | --- |
| Services 01, 02, 03, 07, 09 and 0A (reading) | Flashing, programming, coding, security access |
| Service 04, only through its own path | Actuator tests, immobilizer, mileage changes |
| A fixed list of adapter settings | Free CAN messages, own addresses, commands typed by the user |

Before `04` is sent, all of this must be true at that moment: a complete list of stored codes, the scan is in the database with this vehicle and all its codes, the user confirmed, the VIN is still the same, the speed is 0 where the car gives it, and RPM is exactly 0. `04` is sent at most once for each confirmation and is never repeated.

## Rest of the app

The other modules were checked by reading for unsafe unwraps, number conversions, swallowed errors and transactions, and by running all existing tests. No new faults were found there except BG-108. `try?` is used only for optional data with a fallback and for closing or cleaning up files. The iPhone parts (Face ID, App Switcher, notifications, camera, PDF drawing) were read, not run.

## Deliberate choices

- The checksum of older protocols is not checked again; the ELM327 does that itself and reports `<DATA ERROR`
- KWP messages with a separate length byte are refused instead of guessed
- Older cars without permanent codes or VIN give a partial scan, not a complete one
- Leaving the screen stops live data. A scan that is running finishes and stays with its vehicle
- Formulas and lengths follow SAE J1979 as it is publicly documented; the paid standard was not available

## Given findings

### BG-064 – The next request was sent although the adapter had not reacted to the recovery

- **Severity:** High
- **Cause:** The recovery sent a space and then ignored whether an answer came
- **Files:** `Domain/OBDLink.swift`
- **Reproduced:** `010C` without an answer: the log showed `010C`, a space and `0105`
- **Fix:** After a time-out nothing is sent until the adapter names its type again. If it does not, the connection is closed (`BG-OBD-012`)
- **Regression test:** `OBDSafetyTests.testNothingIsSentUntilTheAdapterIsBackInStep`
- **Remains / to check with hardware:** Whether a real adapter reacts to a space in the same way

### BG-065 – An expired command could still be sent, including `04`

- **Severity:** High
- **Cause:** Bytes waited in a buffer without identity or end time
- **Files:** `Domain/OBDLink.swift`, `Services/BluetoothAdapter.swift`
- **Reproduced:** `04` timed out while notifications were off; it was written when they came on
- **Fix:** Each command is one request with a number and an end time. Expired, withdrawn and cancelled requests are removed; `04` must leave within two seconds
- **Regression test:** `OBDStrictParsingTests.testQueueDropsExpiredAndRevokedCommandsAndIsBounded`, `OBDSafetyTests.testAnExpiredClearIsNeverSentLater`
- **Remains / to check with hardware:** After iOS accepted a write, the app cannot call it back; the result is then shown as unconfirmed

### BG-066 – Stop took up to eight seconds

- **Severity:** Medium
- **Cause:** A waiting request did not react to cancellation
- **Files:** `Domain/OBDLink.swift`
- **Reproduced:** Stop during a request without an answer: 8 s
- **Fix:** Cancellation ends the request at once, exactly one time; the line is checked before the next request
- **Regression test:** `OBDSafetyTests.testStopEndsAPendingQuestionAtOnce`
- **Remains / to check with hardware:** –

### BG-067 – One live value could stay on the screen as live after it stopped

- **Severity:** High
- **Cause:** Freshness was only known for all values together
- **Files:** `Domain/OBDLive.swift`, `Domain/OBDController.swift`, `Features/Diagnostics/OBDViews.swift`
- **Reproduced:** `0105` gave NO DATA while `010C` went on: no warning
- **Fix:** Each value has its own age, module and rate, and is marked "Not live" after two missed answers or when it is too old
- **Regression test:** `OBDLiveMonitorTests.testEachValueAgesOnItsOwn`, `OBDSafetyTests.testOneSilentValueIsMarkedWhileOthersContinue`
- **Remains / to check with hardware:** –

### BG-068 – Writes ignored whether iOS had room

- **Severity:** Medium
- **Cause:** `canSendWriteWithoutResponse` was not read
- **Files:** `Services/BluetoothAdapter.swift`
- **Reproduced:** The app wrote while the stand-in reported a full buffer
- **Fix:** The app waits for `peripheralIsReady`. Writes with confirmation are preferred when offered and go one by one. A command is never split
- **Regression test:** `BluetoothTests.testWritesWaitUntilThereIsRoom`, `BluetoothTests.testConfirmedWritesGoOneByOneAndErrorsEndTheConnection`
- **Remains / to check with hardware:** Which write type the Vgate offers

### BG-069 – Commands were sent to devices that are not an adapter

- **Severity:** Medium
- **Cause:** Any channel that can write and notify was tried
- **Files:** `Domain/OBDLink.swift`, `Services/BluetoothAdapter.swift`, `Features/Diagnostics/OBDViews.swift`
- **Reproduced:** `ATZ` was written to a "Heart monitor" with service `ABCD`
- **Fix:** Without a confirmation only known services are used. Unknown devices need a clear yes (`BG-OBD-014`)
- **Regression test:** `BluetoothTests.testUnknownDevicesReceiveNothingWithoutPermission`
- **Remains / to check with hardware:** A Vgate with other services needs that confirmation once

### BG-070 – Ticks of earlier connections counted for the next one

- **Severity:** Medium
- **Cause:** One set of results for the whole life of the app
- **Files:** `Domain/OBDController.swift`
- **Reproduced:** Ticks of a real connection appeared in the report of the simulated adapter
- **Fix:** One record for each connection, with adapter and vehicle number; at most ten are kept
- **Regression test:** `OBDSafetyTests.testResultsOfConnectionsStayApart`
- **Remains / to check with hardware:** –

### BG-071 – After a failed attempt the previous result looked current

- **Severity:** Medium
- **Cause:** No marker for an old result
- **Files:** `Domain/OBDController.swift`, `Features/Diagnostics/OBDViews.swift`
- **Reproduced:** Connection lost: old scan still shown, no remark
- **Fix:** The old result gets a clear warning with its date and cannot be used for clearing
- **Regression test:** `OBDSafetyTests.testAFailedAttemptMarksTheOldScanAsOld`
- **Remains / to check with hardware:** –

### BG-072 – The size limit did not apply when the end marker was present

- **Severity:** Medium
- **Cause:** The end marker was searched first
- **Files:** `Domain/OBDLink.swift`
- **Reproduced:** An answer of 60,001 bytes was accepted
- **Fix:** The limit (16 KB) is checked before anything is accepted
- **Regression test:** `OBDSafetyTests.testAReplyLargerThanTheLimitIsRefusedEvenWithAnEnd`
- **Remains / to check with hardware:** –

### BG-073 – Clearing was possible when the engine state was unknown

- **Severity:** High
- **Cause:** The check was skipped if the car does not support RPM
- **Files:** `Domain/OBDSession.swift`
- **Reproduced:** Car without RPM: `04` was sent and reported as cleared
- **Fix:** RPM must be supported and be exactly 0 now, from every module that gives it. Speed must be 0 where supported. Otherwise nothing is sent (`BG-OBD-015`)
- **Regression test:** `OBDSafetyTests.testClearingNeedsAKnownEngineStateAndAStandingCar`
- **Remains / to check with hardware:** Cars without RPM cannot be cleared with this app

### BG-074 – "No stored or pending codes left" without having read the pending codes

- **Severity:** High
- **Cause:** Only the stored codes decided
- **Files:** `Domain/OBDSession.swift`
- **Reproduced:** Service 07 without an answer: result "cleared"
- **Fix:** "Cleared and checked" needs a complete answer of all modules for stored and pending codes
- **Regression test:** `OBDSafetyTests.testClearedOnlyWhenPendingCodesWereReadToo`
- **Remains / to check with hardware:** –

### BG-075 – Another car than the chosen vehicle only gave a warning

- **Severity:** High
- **Cause:** VIN was compared on the screen only
- **Files:** `Domain/OBDController.swift`, `Domain/OBDSession.swift`, `Features/Diagnostics/OBDViews.swift`
- **Reproduced:** Found in the source: Save and Clear stayed active
- **Fix:** Blocked in the logic (`BG-OBD-016`). The user opens the right vehicle or corrects the stored number. Without a readable VIN a confirmation for that scan is needed. The VIN is read again before clearing
- **Regression test:** `OBDSafetyTests.testAnotherCarCanNeverBeSavedOrCleared`, `OBDSafetyTests.testTheCarIsSwappedBeforeClearing`, `OBDSafetyTests.testAnUnknownNumberNeedsConfirmationForThisScan`
- **Remains / to check with hardware:** A car without a VIN over OBD2 depends on the confirmation

### BG-076 – Clearing stayed possible after the saved scan was deleted

- **Severity:** High
- **Cause:** Only a true/false value was kept
- **Files:** `Domain/OBDController.swift`
- **Reproduced:** Clear was available with a session that does not exist
- **Fix:** Directly before clearing the database is checked: session, vehicle and all codes (`BG-OBD-017`)
- **Regression test:** `OBDSafetyTests.testTheSavedScanMustStillExist`
- **Remains / to check with hardware:** –

### BG-077 – The answer of one module hid the refusal of another

- **Severity:** High
- **Cause:** Refusals were dropped when any module answered
- **Files:** `Domain/OBDMessages.swift`, `Domain/OBDSession.swift`
- **Reproduced:** `7E8` gave codes, `7E9` refused: scan shown as complete
- **Fix:** An outcome for each module: data, refused, busy or no answer. Clearing counts as refused only if every module refused
- **Regression test:** `OBDStrictParsingTests.testOutcomesArePerModule`, `OBDSafetyTests.testAModuleThatRefusesOrIsMissingIsReported`, `OBDSafetyTests.testOneModuleThatRefusesIsNotNothingCleared`
- **Remains / to check with hardware:** –

### BG-078 – A list shorter than the counter of the car was accepted

- **Severity:** Medium
- **Cause:** Only a completely empty list was compared
- **Files:** `Domain/OBDSession.swift`
- **Reproduced:** Counter 2, one code read: no warning
- **Fix:** The counter of each module is compared with its own list
- **Regression test:** `OBDSafetyTests.testAListShorterThanTheCounterIsIncomplete`
- **Remains / to check with hardware:** Some cars count differently; the app then says incomplete, never clean

### BG-079 – An empty answer of an older car became "no codes"

- **Severity:** High
- **Cause:** Any even length was accepted
- **Files:** `Domain/OBDMessages.swift`
- **Reproduced:** `48 6B 10 43 A1` gave an empty list
- **Fix:** Older protocols need exactly three code positions for each message
- **Regression test:** `OBDStrictParsingTests.testOlderProtocolsNeedCompleteAnswers`
- **Remains / to check with hardware:** –

### BG-080 – A short list of supported values was used without a warning

- **Severity:** Medium
- **Cause:** Length was not checked
- **Files:** `Domain/OBDSession.swift`
- **Reproduced:** `7E8 03 41 00 98` gave a connection without any value
- **Fix:** The list must be four bytes; what is missing is reported for each module
- **Regression test:** `OBDSafetyTests.testATooShortListOfValuesIsNotAnEmptyList`
- **Remains / to check with hardware:** –

### BG-081 – A live value could jump between modules

- **Severity:** Medium
- **Cause:** The first module that answered was used
- **Files:** `Domain/OBDSession.swift`
- **Reproduced:** 40 °C and then 80 °C from another module
- **Fix:** Each value has one fixed module, shown on the screen
- **Regression test:** `OBDSafetyTests.testAValueNeverSwitchesModule`
- **Remains / to check with hardware:** The module with the lowest address is used

### BG-082 – A VIN of an older car could be built from wrong parts

- **Severity:** Medium
- **Cause:** Parts were sorted but not counted
- **Files:** `Domain/OBDMessages.swift`
- **Reproduced:** Part 3 twice without part 4, and parts 6 to 10, were accepted
- **Fix:** Parts 1 to 5 must each be there exactly once; filler only at the start
- **Regression test:** `OBDStrictParsingTests.testOlderVehicleNumberNeedsEveryPartOnce`
- **Remains / to check with hardware:** The order of arrival is free

### BG-083 – Freeze frame of a second module was missed

- **Severity:** Medium
- **Cause:** Only the first answer was used
- **Files:** `Domain/OBDSession.swift`, `Features/Diagnostics/OBDViews.swift`
- **Reproduced:** Second module had the frame: nothing was stored
- **Fix:** Every module is read, and VIN is taken from the module that has it. The limit to frame 0 is shown on the screen
- **Regression test:** `OBDSafetyTests.testFreezeFrameAndNumberOfASecondModule`
- **Remains / to check with hardware:** Only frame 0 is read

### BG-084 – Malformed multi-frame messages were accepted

- **Severity:** Medium
- **Cause:** Lengths, order and addresses were only partly checked
- **Files:** `Domain/OBDMessages.swift`
- **Reproduced:** Four malformed forms were accepted
- **Fix:** Strict checks of length, order, address and repeated answers
- **Regression test:** `OBDStrictParsingTests.testMalformedLengthsAndSequencesAreRejected`, `OBDStrictParsingTests.testSequenceNumbersRollOver`
- **Remains / to check with hardware:** –

### BG-085 – "Live data for 30 seconds" measured only time

- **Severity:** Medium
- **Cause:** Elapsed time and one answer were enough
- **Files:** `Domain/OBDLive.swift`, `Domain/OBDController.swift`
- **Reproduced:** Found in the source
- **Fix:** Every chosen value must be fresh for 30 seconds without a break, with at least ten samples; the report has the numbers
- **Regression test:** `OBDLiveMonitorTests.testThirtySecondsCountOnlyWithContinuousSamples`, `OBDLiveMonitorTests.testElapsedTimeWithFewSamplesProvesNothing`
- **Remains / to check with hardware:** –

### BG-086 – The voltage of the adapter was called "Battery voltage"

- **Severity:** Low
- **Cause:** Unclear name
- **Files:** `Domain/OBDSession.swift`, `Features/Diagnostics/OBDViews.swift`
- **Reproduced:** `ATRV` was saved as Battery voltage
- **Fix:** "Adapter supply voltage", next to "Control module voltage" from the car
- **Regression test:** `OBDSessionTests.testConnectReadSaveAndClear`
- **Remains / to check with hardware:** –

## Extra findings

### BG-087 – A saved failed scan was shown as "No fault codes" in the list

- **Severity:** High
- **Cause:** The list looked only at the number of codes
- **Files:** `Domain/OBDSession.swift`, `Features/Diagnostics/DiagnosticsViews.swift`
- **How it shows:** Saved scan without an answer on service 03
- **Fix:** A fixed sentence in the notes marks an incomplete scan; list, detail, comparison and PDF use it
- **Regression test:** `OBDSafetyTests.testPartialAndFailedScansStayVisibleAfterSaving`
- **Remains / to check with hardware:** Removing that sentence by hand removes the mark

### BG-088 – Comparison called codes "No longer present" when the later scan had failed

- **Severity:** High
- **Cause:** Unread was treated as absent
- **Files:** `Domain/Automotive.swift`, `Features/Diagnostics/DiagnosticsViews.swift`
- **How it shows:** Compare a scan with P0301 with a failed scan
- **Fix:** They are listed as unknown
- **Regression test:** `OBDSafetyTests.testPartialAndFailedScansStayVisibleAfterSaving`
- **Remains / to check with hardware:** –

### BG-089 – A silent car or adapter was noticed only after minutes

- **Severity:** Medium
- **Cause:** Each request waited its full time
- **Files:** `Domain/OBDSession.swift`, `Domain/OBDController.swift`
- **How it shows:** Time limits added up: 26 s with one live value, minutes for a scan
- **Fix:** After three time-outs in a row the connection closes
- **Regression test:** `OBDSafetyTests.testASilentCarEndsQuickly`
- **Remains / to check with hardware:** Time limits have to prove themselves on a real car

### BG-090 – A loose end marker at the start shifted all answers

- **Severity:** High
- **Cause:** Every `>` counted as an answer
- **Files:** `Domain/OBDLink.swift`
- **How it shows:** A `>` before the first answer
- **Fix:** Empty parts are ignored; unexpected data forces a check first
- **Regression test:** `OBDSafetyTests.testStrayPromptsDoNotShiftAnswers`, `OBDSafetyTests.testUnaskedDataForcesACheckFirst`
- **Remains / to check with hardware:** –

### BG-091 – An unsaved scan disappeared without a question

- **Severity:** Medium
- **Cause:** Reading again or connecting replaced it
- **Files:** `Domain/OBDController.swift`, `Features/Diagnostics/OBDViews.swift`
- **How it shows:** Read again after an unsaved scan
- **Fix:** The app asks first; connecting again for the same car keeps it
- **Regression test:** Screen: only type-checked; OBDSafetyTests.testAFailedAttemptMarksTheOldScanAsOld
- **Remains / to check with hardware:** Check on the iPhone

### BG-092 – A scan could not be linked to an inspection, so it was never in its PDF

- **Severity:** Medium
- **Cause:** No choice on the screen
- **Files:** `Domain/OBDController.swift`, `Features/Diagnostics/OBDViews.swift`, `Domain/ReportBuilder.swift`, `Features/Inspections/ReportView.swift`
- **How it shows:** Found in the source
- **Fix:** Choice of inspection of the same vehicle; the PDF also says when a scan was incomplete
- **Regression test:** `OBDSafetyTests.testAScanCanBelongToAnInspection`, `OBDSafetyTests.testIncompleteScanIsInTheInspectionReport`
- **Remains / to check with hardware:** –

### BG-093 – Live data pushed the start of the conversation out of the test report

- **Severity:** Medium
- **Cause:** One list of 150 lines
- **Files:** `Domain/OBDLink.swift`
- **How it shows:** Report after a minute of live data
- **Fix:** The first 70 lines stay; live data is logged only the first time and when it fails
- **Regression test:** `OBDSafetyTests.testReportIsPrivateAndKeepsTheBeginning`
- **Remains / to check with hardware:** –

### BG-094 – After a loss during clearing the message was always "may or may not be gone"

- **Severity:** High
- **Cause:** The app did not know whether `04` had been sent
- **Files:** `Domain/OBDLink.swift`, `Domain/OBDSession.swift`, `Domain/OBDController.swift`
- **How it shows:** Loss before `04`, and after the confirmation
- **Fix:** Not sent, unknown, and confirmed but not checked are different results
- **Regression test:** `OBDSafetyTests.testLosingTheConnectionAroundClearingSaysWhatIsKnown`, `OBDSafetyTests.testAStalledClearIsReportedAsNotSent`
- **Remains / to check with hardware:** –

### BG-095 – A diesel car also got empty petrol monitors

- **Severity:** Low
- **Cause:** Monitors of a second module were added as Unsupported
- **Files:** `Domain/OBDMessages.swift`
- **How it shows:** Diesel engine module and a second module
- **Fix:** Empty monitors are not added
- **Regression test:** `OBDStrictParsingTests.testASecondModuleAddsNoEmptyMonitors`
- **Remains / to check with hardware:** –

### BG-096 – Codes from the adapter were saved as "Moderate"

- **Severity:** Medium
- **Cause:** Default value of the database
- **Files:** `Domain/OBDSession.swift`, `Features/Diagnostics/DiagnosticsViews.swift`
- **How it shows:** Any saved scan
- **Fix:** The session says that severity was not assessed, and the badge is hidden
- **Regression test:** `OBDSafetyTests.testAScanCanBelongToAnInspection`
- **Remains / to check with hardware:** No change to the database; the stored default stays

### BG-097 – Typed mileage was reset, and an old mileage was saved with the date of today

- **Severity:** Medium
- **Cause:** Filled in again each time the screen appeared
- **Files:** `Features/Diagnostics/OBDViews.swift`
- **How it shows:** Go to Live data and back
- **Fix:** Filled in once for each scan, and only from the odometer of the car
- **Regression test:** Screen: only type-checked
- **Remains / to check with hardware:** Check on the iPhone

### BG-098 – The search time ran while iOS asked for permission

- **Severity:** Low
- **Cause:** Timer started too early
- **Files:** `Services/BluetoothAdapter.swift`
- **How it shows:** Found in the source
- **Fix:** The time starts when the search really starts
- **Regression test:** `BluetoothTests.testOpensOnlyAfterNotificationsAreConfirmed`
- **Remains / to check with hardware:** –

### BG-099 – No text for a misfire in cylinders 10 to 12

- **Severity:** Low
- **Cause:** Only one digit was read
- **Files:** `Domain/OBDCodes.swift`
- **How it shows:** `P0310` had no text
- **Fix:** All twelve cylinders
- **Regression test:** `OBDStrictParsingTests.testMisfireOfEveryCylinderAndOtherCodesStayApart`
- **Remains / to check with hardware:** –

### BG-100 – A restart of the adapter during use was not noticed

- **Severity:** High
- **Cause:** The adapter loses its settings; the app went on
- **Files:** `Domain/OBDLink.swift`, `Domain/OBDSession.swift`
- **How it shows:** Start message in the middle of a scan
- **Fix:** The connection closes (`BG-OBD-013`); after a pause the protocol is compared first
- **Regression test:** `OBDSafetyTests.testARestartedAdapterEndsTheConnection`
- **Remains / to check with hardware:** A restart of the real adapter

### BG-101 – Late messages of a closed connection could reach the next one

- **Severity:** Medium
- **Cause:** Only the device was compared, not the connection
- **Files:** `Services/BluetoothAdapter.swift`, `Domain/OBDController.swift`
- **How it shows:** Close and connect again at once
- **Fix:** The app waits until iOS reports the old connection as gone; characteristics are compared with their service
- **Regression test:** `BluetoothTests.testOldCallbacksDoNotTouchANewConnection`, `BluetoothTests.testCancellingEndsAnAttemptOnceAndALateConnectionIsRefused`
- **Remains / to check with hardware:** Timing of real iOS

### BG-102 – Notifications or services that stopped were not noticed

- **Severity:** Medium
- **Cause:** No reaction to these messages of iOS
- **Files:** `Services/BluetoothAdapter.swift`
- **How it shows:** Notifications turned off while open
- **Fix:** Counts as a lost connection
- **Regression test:** `BluetoothTests.testSubscriptionProblems`
- **Remains / to check with hardware:** –

### BG-103 – The adapter stayed connected for one vehicle while the screen of another could save and clear

- **Severity:** High
- **Cause:** The connection did not know its vehicle
- **Files:** `Domain/OBDController.swift`, `Features/Diagnostics/OBDViews.swift`
- **How it shows:** Connect in vehicle A and open vehicle B
- **Fix:** Connection, scan, save and clear belong to one vehicle
- **Regression test:** `OBDSafetyTests.testAScanOfOneVehicleNeverMovesToAnother`
- **Remains / to check with hardware:** –

### BG-104 – The same scan could be saved twice

- **Severity:** Medium
- **Cause:** Each save made a new session
- **Files:** `Domain/OBDController.swift`
- **How it shows:** Save, restore a backup and save again
- **Fix:** A scan keeps one identity; saving again changes nothing
- **Regression test:** `OBDSafetyTests.testSavingTwiceKeepsOneSessionAndLaterEdits`, `OBDSafetyTests.testScansSurviveBackupAndRestore`
- **Remains / to check with hardware:** –

### BG-105 – Reading or clearing went on in the background and during a restore

- **Severity:** Medium
- **Cause:** Only live data stopped
- **Files:** `App/RootView.swift`, `Domain/OBDController.swift`, `Features/Settings/SettingsView.swift`
- **How it shows:** Found in the source
- **Fix:** In the background, reading stops and a clear that was not sent is dropped. A restore closes the connection first and is refused during clearing
- **Regression test:** `OBDSafetyTests.testGoingToTheBackground`
- **Remains / to check with hardware:** Real behavior of iOS in the background

### BG-106 – The test report could contain the name of a device, the VIN after a mixed-up answer, and the mileage

- **Severity:** Medium
- **Cause:** Only the answer to `0902` was hidden
- **Files:** `Domain/OBDLink.swift`, `Domain/OBDController.swift`
- **How it shows:** VIN as the answer to another request
- **Fix:** Only names of known adapters; answers with VIN or mileage are always hidden
- **Regression test:** `OBDSafetyTests.testReportIsPrivateAndKeepsTheBeginning`
- **Remains / to check with hardware:** –

### BG-107 – Two connection attempts at once could leave two connections open

- **Severity:** Low
- **Cause:** An attempt that was cancelled before it opened still opened
- **Files:** `Domain/OBDController.swift`, `Domain/OBDSession.swift`
- **How it shows:** Connect twice at the same moment, during this audit
- **Fix:** Only the last attempt remains
- **Regression test:** `OBDSafetyTests.testConnectingTwiceAtOnceLeavesOneConnection`
- **Remains / to check with hardware:** –

### BG-108 – `testChoicesAndTitle` failed now and then

- **Severity:** Low
- **Cause:** The test depended on the random order of JSON fields
- **Files:** `Tests/GarageCoreTests/MaintenanceWorkTests.swift`
- **How it shows:** About one in three runs
- **Fix:** The test handles both orders and checks that the field is gone. The app was correct
- **Regression test:** `MaintenanceWorkTests.testChoicesAndTitle`
- **Remains / to check with hardware:** –

## Still to do with an iPhone, adapter and car

The list is in [OBD2 with Bluetooth](../OBD2-Bluetooth.md#from-beta-to-final).
