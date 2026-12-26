# Audit 1: stability

This document has three rounds. Round 1 has BG-001 to BG-021, [round 2](#round-2) has BG-022 to BG-035, [round 3](#round-3) has BG-036 to BG-063.

An audit of the source code on `main`, done during the development of V1.0. Each finding was checked against the code first. BG-001 to BG-007 and most of the others were reproduced with a test on the old code; BG-017 and BG-019 to BG-021 were found by reading.

## Results

| Check | Result |
| --- | --- |
| Tests on Linux | 246 of 246 pass: the 223 existing tests and 23 new ones |
| Same tests with the clock in Amsterdam, Auckland and Los Angeles | Pass |
| Old backups of V0.1.0, V0.2.0 and V0.2.1, and all migrations | Pass; no migration was changed and the schema stays at 12 |
| Type check of the screens | Passes against stand-ins for Apple's frameworks, not the iOS SDK |
| iOS build, simulator and iPhone | **Not done** |

Four existing tests changed because the required behavior changed. Three that expect parts to return to stock now choose that explicitly. The assertion that long labels are cut off was replaced by a test that they are refused.

## Findings

| ID | Severity | Fixed in | Regression test |
| --- | --- | --- | --- |
| BG-001 | High | `Domain/Expenses.swift`, `Features/Finance/ExpenseViews.swift` | `testChangeOfEveryTermKeepsHistory`, `testEndedExpenseCanBeExtended`, `testUnconfirmedPaymentsStayOpenWithTheirOldTerms` |
| BG-002 | High | `Repositories/PartStore.swift`, `Repositories/GarageStore.swift`, `Domain/Projects.swift`, `Components/ModuleList.swift`, detail screens | `testDeletingWorkKeepsPartsUsedUnlessChosen` |
| BG-003 | High | `Domain/Mileage.swift`, `Domain/CostLedger.swift`, `Features/Finance/FinanceViews.swift` | `testDistanceCoversExactlyThePeriod`, `testDistanceAcrossDaylightSaving`, `testRateUsesCostsAndMileageOfTheSameDays` |
| BG-004 | Medium | `Domain/Expenses.swift` | `testLongRunningExpenseNeverStops` |
| BG-005 | Medium | `Repositories/PartStore.swift` | `testOpeningStockIsBookedOnce` |
| BG-006 | Medium | `Domain/Fuel.swift`, `Domain/CostLedger.swift`, `Features/Finance/FuelViews.swift`, `Features/PreTrip/TripViews.swift` | `testConsumptionRespectsMileageStatus`, `testConsumptionEdgeCases` |
| BG-007 | Medium | `Domain/VehicleLabels.swift`, `Repositories/MileageStore.swift`, `Components/VehicleLabelViews.swift` | `testLabelsAreNeverLostSilently` |
| BG-008 | High | `Domain/Expenses.swift`, `Domain/CostLedger.swift`, `Domain/ReminderTopics.swift` | `testPaymentsAreRecognizedInAnotherTimeZone` |
| BG-009 | High | `Domain/ReminderTopics.swift` | `testEarlyRemindersAreForLaterPayments` |
| BG-010 | Medium | `Repositories/MileageStore.swift` | `testTireCorrectionUpdatesTheSet` |
| BG-011 | Medium | `Repositories/GarageStore.swift` | `testMovedRecordsLeaveTheirOldLinks` |
| BG-012 | Medium | `Domain/Projects.swift` | `testProjectStatusThroughEditing` |
| BG-013 | Low | `Domain/Tools.swift` | `testOlderCalibrationKeepsNewerDates` |
| BG-014 | Medium | `Domain/Expenses.swift` | `testUnconfirmedPaymentsStayOpenWithTheirOldTerms` |
| BG-015 | Low | `Domain/Expenses.swift`, `Domain/ReminderPlan.swift` | `testArchivedVehicleGivesNoPaymentsOrReminders` |
| BG-016 | Low | `Domain/Projects.swift` | `testDeletingEmptyProjectDoesNotCountModificationTwice` |
| BG-017 | Low | `Features/Finance/FinanceViews.swift` | None: screen code, see the device test |
| BG-018 | Low | `Domain/ModuleReport.swift`, `Domain/CostLedger.swift` | `testCostReportCanBeLimitedToOneCategory` |
| BG-019 | Low | `App/Navigation.swift`, `Features/Finance/FinanceViews.swift` | None: screen code, see the device test |
| BG-020 | Low | `Domain/RecordFields.swift`, `Domain/Trips.swift` | `testHugeImportedValuesDoNotStopTheApp` |
| BG-021 | Low | `Repositories/GarageStore.swift` | `testFilesSurviveARolledBackDelete` |

### BG-001

- **Cause:** Only amount, interval, category and start date froze the past, and only when a next payment existed. An ended expense was recalculated in full. Unconfirmed payments were always recalculated.
- **Reproduce:** Automatic €10 per month, 10 Jan – 20 Apr. In June change it to weekly: €40 became €180. Manual expense: change the amount, and all overdue payments took the new amount.
- **Fix:** Every change of amount, interval, category, name, supplier, payment method or automatic/manual first records past payments with the old terms: paid if automatic, open if not confirmed. Without a future payment the series ends at its last recorded payment.

### BG-002

- **Cause:** Deleting work always returned its parts to stock.
- **Reproduce:** Use 4 of 10 L in maintenance and delete the record: stock went back to 10 L.
- **Fix:** Used parts stay used by default and leave a stock movement with the original date and price. If parts were used, the app asks: *parts stay used* or *put parts back in stock*. Same for maintenance, projects and modifications. Reservations are always released.

### BG-003

- **Cause:** Distance ran from the first cost to the last reading, while all costs in the period were counted.
- **Reproduce:** 2,000 km until February, €100 in January, €900 in May: all €1,000 was divided by 2,000 km. A month between two readings showed no distance.
- **Fix:** Distance is measured between midnights. A boundary between two readings is interpolated and labelled estimated; outside the readings nothing is invented. Only costs of the measured days count, and those days are shown. Calendar days are used, so daylight saving has no effect.

### BG-004

- **Cause:** The series was generated from the first payment and stopped at 5,000.
- **Reproduce:** Daily expense since 2000: no next payment after 2013.
- **Fix:** No maximum. The first requested payment is calculated directly. A custom interval must be 1 to 36,500 days.

### BG-005

- **Cause:** Every save with an opening quantity added a movement.
- **Reproduce:** Save a part twice with opening stock 10: stock 20.
- **Fix:** Opening stock is only added to a part without movements, with a fixed id, in the same transaction as the part.

### BG-006

- **Cause:** Fuel statistics did not look at the status of a reading, and a lower reading became the new starting point.
- **Reproduce:** Readings 13,000, 99,000 (ignored), 14,000: a distance of 86,000 km. Readings 1,000, 900, 2,000: 2.7 instead of 6.0 L/100 km.
- **Fix:** Ignored and doubtful readings count as a refill without mileage until verified; the app says how many. A verified lower reading restarts the measurement. A top-up at the same mileage counts with the distance before it.

### BG-007

- **Cause:** Labels beyond 10 and characters beyond 40 were cut off without a message.
- **Reproduce:** Enter 12 labels and save: 10 remained.
- **Fix:** Nothing is cut off. The limits and the count are shown, and saving too many or too long labels is refused with an explanation.

### BG-008

- **Cause:** Payments were matched on the exact moment of midnight.
- **Reproduce:** Confirm payments in the Netherlands, open the app in the UK: paid bills were overdue again and automatic ones counted twice.
- **Fix:** Payments are matched on calendar day.

### BG-009

- **Cause:** Only the next three payments were considered, also when their reminder moment had passed.
- **Reproduce:** Weekly payment with a reminder 30 days before: never a notification.
- **Fix:** The search starts at the first payment whose reminder is still ahead.

### BG-010

- **Cause:** A corrected mounting mileage was not copied to the tire set.
- **Reproduce:** Correct 45,000 to 40,000 km: the set kept the old distance, and editing the set undid the correction.
- **Fix:** The set and its distance follow the correction.

### BG-011

- **Cause:** A defect or record moved to another car kept its project or accident.
- **Reproduce:** Move a linked defect: its costs differed between the car and all cars.
- **Fix:** Links to work of the old car are removed. A record made from a project cannot be moved.

### BG-012

- **Cause:** The editor skipped the steps of the Complete button.
- **Reproduce:** Set a project to completed by editing: parts stayed reserved. Reopen it: the completion date and mileage stayed.
- **Fix:** Reservations are released, reopening clears the completion, and a completion date before the start is refused.

### BG-013

- **Cause:** The last entered check always won.
- **Reproduce:** Enter an old calibration afterwards: the newer dates were overwritten.
- **Fix:** Only the latest check sets the dates; older ones go to the history.

### BG-014

- **Cause:** Switching from manual to automatic counted the whole past.
- **Reproduce:** Unpaid bills became paid.
- **Fix:** Unpaid payments stay open.

### BG-015

- **Cause:** Archived cars were not skipped.
- **Reproduce:** Archive a car: its payments and maintenance reminders remained.
- **Fix:** Archived cars give no upcoming payments or reminders.

### BG-016

- **Cause:** Deleting a project always made the costs of its modification count again.
- **Reproduce:** Modification counted with a maintenance record, project without costs: delete the project and the amount counted twice.
- **Fix:** Only when the project itself carried costs.

### BG-017

- **Cause:** A chosen category remained after choosing another label.
- **Reproduce:** Empty overview without a visible reason.
- **Fix:** A category that does not exist in the selection is not applied.

### BG-018

- **Cause:** The category was not passed to the PDF.
- **Reproduce:** Choose a category and create a PDF: all costs were in it.
- **Fix:** The PDF follows the category and names it.

### BG-019

- **Cause:** The list of costs was opened outside the stored navigation path.
- **Reproduce:** Found by reading: going back from a cost line could skip the list.
- **Fix:** The list is a normal route.

### BG-020

- **Cause:** Quantity × price of a manipulated import could overflow.
- **Reproduce:** Import a backup with extreme values: the app could stop at every start.
- **Fix:** These calculations have an upper limit.

### BG-021

- **Cause:** Unused files were removed before a transaction was final.
- **Reproduce:** A delete that was rolled back could already have lost its photo.
- **Fix:** Files are only removed after the transaction.

## Reviewed without a new confirmed bug

Migrations and triggers, backup and restore, SQL import and export, ZIP reading, procedures and revisions, accident history, pre-trip checks, AutoScout24 and RDW imports, download limits and cancellation, the Face ID lock rules, draft recovery and PDF contents. Force unwraps were checked one by one; the remaining ones are on fixed values. Reading and tests cannot prove that no other bugs exist.

## Remaining limitations

- Payments or stock that an earlier version already changed wrongly are not repaired automatically. Check ended expenses and deleted work once.
- *Also correct earlier payments* does not change payments that were already recorded separately; change those one by one.
- Calendar days are recognized from 10 hours behind to 13 hours ahead of the time zone where a payment was entered. A date in the editor can be shown one day earlier while abroad.
- Mileage between two readings is a straight line, so a distance marked as estimated is an approximation.
- A mileage typed much too high makes the correct ones after it look too low, until you ignore or correct it.
- The database is protected by iOS file protection and is not encrypted separately.

## Outstanding iPhone tests

- [ ] Change the amount of a recurring expense that already ended: the total does not change
- [ ] Delete maintenance, a project and a modification with used parts: both choices appear, and the stock follows your choice
- [ ] Cost per kilometer of a month without a reading on the first and last day: marked as estimated, with the days it was measured over
- [ ] Enter 11 labels: a red message appears and saving is refused; nothing disappears
- [ ] Enter a refill with a mileage that is too low: the statistics name one reading that was left out
- [ ] Costs → All costs in this selection → a cost → back returns to the list; repeat after restarting the app
- [ ] Costs of all vehicles: choose a category, then a label without it: all costs of that label appear
- [ ] Cost PDF with a category chosen: only that category

The complete list, including round 2, is in [Testing.md](../Testing.md#device-checklist).

# Round 2

A second audit of `main` after commit `10357b1`. The tests were written first and run on that code. Every finding below failed there, except the checks that need functions that did not exist yet: BG-024 was reproduced with a separate test that stopped the test program, and BG-028 by listing all report names.

## Results of round 2

| Check | Result |
| --- | --- |
| Tests on Linux | 268 of 268 pass: 246 existing and 22 new ones |
| Same tests with the clock in Amsterdam, Auckland and Los Angeles | Pass |
| Old backups of V0.1.0, V0.2.0 and V0.2.1, and all migrations | Pass; the schema stays at 12 |
| Type check of the screens | Passes against stand-ins for Apple's frameworks, not the iOS SDK |
| iOS build, simulator and iPhone | **Not done** |

Two existing tests (`ProjectTests`, `WorkflowTests`) now enter a start date. They completed a project before its start date and relied on the behavior of BG-026. Their assertions did not change.

## Confirmed in round 2

| ID | Severity | Fixed in | Regression test |
| --- | --- | --- | --- |
| BG-022 | Medium | `Domain/Fuel.swift` | `testTopUpNeverLandsInAnOlderMeasurement`, `testTopUpStillCountsInTheRunningMeasurement` |
| BG-023 | High | `Domain/Expenses.swift`, `Features/Finance/ExpenseViews.swift` | `testEndingAnExpenseKeepsWhatWasPaid`, `testEndingAManualExpenseKeepsUnpaidPayments`, `testExtendingAnExpenseAddsNoPastPayments`, `testDeletingAManualExpenseKeepsUnpaidPayments`, `testDeletingWithUnpaidPaymentsIsAChoice` |
| BG-024 | Medium | `Domain/Fuel.swift`, `Domain/CostLedger.swift`, `Features/Finance/FuelViews.swift` | `testImportedExtremeRefillsAreLeftOutAndRefused` (SQL import, restore, editing), `testFuelStatisticsSurviveEveryNumber` |
| BG-025 | Medium | `Domain/Projects.swift`, `Repositories/PartStore.swift`, `Features/Projects/ProjectViews.swift` | `testClosedProjectsCannotReserve` |
| BG-026 | Medium | `Domain/Projects.swift` | `testCompletingBeforeTheStartIsRefused` |
| BG-027 | High | `Repositories/PartStore.swift`, `Repositories/GarageStore.swift`, `Domain/DemoData.swift`, `Features/Workshop/PartViews.swift` | `testPartWithHistoryCannotBeDeleted`, `testRemovingDemoDataKeepsOwnHistory` |
| BG-028 | Low | `Domain/ReportBuilder.swift`, `Services/PDFRenderer.swift`, `Domain/RecordFields.swift`, `Domain/Projects.swift` | `testReportFieldsAreTranslated`: lists every field and choice that is equal in both languages |
| BG-029 | Medium | `Repositories/GarageStore.swift`, `Repositories/PartStore.swift`, `Database/Backup.swift` | `testEverythingSavedCanBeRestored` |
| BG-030 | Medium | `Domain/Expenses.swift` | `testStoppingAfterAPriceChange` |
| BG-031 | Low | `Domain/Modifications.swift` | `testRemovedModificationReservesNothing` |
| BG-032 | Medium | `Repositories/MileageStore.swift` | `testMileageDisappearsWithItsOnlyReading` |
| BG-033 | Low | `Repositories/MileageStore.swift` | `testReopenedProjectKeepsItsRecordAndAddsItsNewMileage` |
| BG-034 | Low | `Domain/Projects.swift` | `testProjectStaysWithItsVehicle` |
| BG-035 | Low | `Domain/Expenses.swift` | `testAncientImportedStartDateStaysFast` |

### BG-022

- **Cause:** A refill at the same mileage was added to the last measured distance, also when the measurement had started again since.
- **Reproduce:** 10,000 km, 10,500 km (30 L), then a missed refill at 11,000 km and a top-up of 5 L at 11,000 km: the old 500 km got 35 L.
- **Fix:** A top-up only counts with a distance of the running measurement. A missed refill, another fuel or a verified other odometer starts a new one.

### BG-023

- **Cause:** The last payment date was not treated as a change of the terms, and deleting a manual expense did not record its unpaid payments.
- **Reproduce:** €10 per month since January. In June set the last payment to 1 March: six payments became two. Extend an ended expense: the months in between were added as paid. Delete a manual expense: unpaid payments disappeared.
- **Fix:** Ending or extending applies from now: nothing is removed or added in the past. *Also correct earlier payments* does recalculate the past. An extension to a date that is also in the past is refused with that explanation. Deleting asks whether unpaid payments stay.

### BG-024

- **Cause:** Quantity × price was converted to a whole number without a limit. A backup may contain numbers up to 10,000,000,000,000.
- **Reproduce:** Import SQL with such a quantity and price: the import is accepted and calculating the refill stops the app.
- **Fix:** Quantity, price (in thousandths), total (in cents) and mileage of a refill are at most 999,999,999; within that range no calculation can overflow. An imported refill above it stays visible and unchanged, is left out of the statistics with a message, and cannot be saved until it is corrected.

### BG-025

- **Cause:** Only the screen checked the status.
- **Reproduce:** Reserve parts for a completed or cancelled project: the reservation was accepted.
- **Fix:** The storage layer refuses reservations for closed projects, also through other paths, and refuses using reserved parts of a cancelled project. Releasing is always possible. After reopening, reserving works again.

### BG-026

- **Cause:** Completing moved the start date back to the completion date.
- **Reproduce:** Start 10 March, complete on 9 March: the start became 9 March.
- **Fix:** Refused with both ways of completing, and nothing is saved halfway. A project without a start date still gets the completion date.

### BG-027

- **Cause:** Only current use was checked. Movements and the stock log are deleted together with the part.
- **Reproduce:** Use a part, delete the maintenance, delete the part: its history was gone. Removing demo data did the same with demo parts used in your own work.
- **Fix:** A part with any use, movement, reservation or log entry can only be archived. Only a part with nothing but its opening stock can be deleted, for a typing mistake.

### BG-028

- **Cause:** Partly confirmed. *Open* is the same word in Dutch, so that label was never wrong. The line at the top of every PDF page was always English, and an empty choice was printed as *None* in English only.
- **Reproduce:** Create a Dutch PDF: *Vehicle Inspection & Maintenance* above every page.
- **Fix:** Both follow the language now, and *Open* uses the same translation function.

### BG-029

- **Cause:** Saving had no upper limit, restoring did.
- **Reproduce:** A refill of 999,999.999 L at €999,999.999: saved, but every later backup was refused when restoring.
- **Fix:** Saving uses the same limit as restoring. The value of used parts is refused above a limit instead of cut off.

### BG-030

- **Cause:** After a price change the first payment is the next one, and a last payment before it was refused.
- **Reproduce:** Change the price in June, then stop on 30 June: error.
- **Fix:** Allowed; no more payments follow.

### BG-031

- **Cause:** Only cancelled modifications released their parts.
- **Reproduce:** Set a modification with reserved parts to removed: the parts stayed reserved.
- **Fix:** Released for both.

### BG-032

- **Cause:** Without any reading left the old value stayed.
- **Reproduce:** First refill of a car with 900,000 km by mistake, delete it: the car kept 900,000 km.
- **Fix:** The mileage becomes unknown again. A mileage you entered with the car itself stays.

### BG-033

- **Cause:** The completion mileage of a converted project was always hidden behind its maintenance record.
- **Reproduce:** Convert, reopen, complete a month later with a higher mileage: the new mileage was not used.
- **Fix:** A later completion is a reading of its own. Costs still count once.

### BG-034

- **Cause:** The storage layer accepted another vehicle for an existing project. No screen offers this.
- **Reproduce:** Save a project with another vehicle: its defects, accident and modifications stayed with the old car.
- **Fix:** Refused.

### BG-035

- **Cause:** An imported start date had no lower limit.
- **Reproduce:** Daily expense with a start date far before 1900: more than a million payments were calculated.
- **Fix:** Payments before 1900 are not calculated.

## Rejected in round 2

| Suspicion | Why it is not a bug |
| --- | --- |
| *Open* in Dutch reports is untranslated (BG-028) | The Dutch word is also *Open*. |
| Ticking a task of a completed or cancelled project must be refused | It changes no status, stock or costs, and finishing the administration afterwards is useful. |
| Reopening a converted project counts costs twice | Tested: costs and stock count once, before and after completing again and after deleting the project. |
| Changing or refusing a used quantity leaves the stock or project half changed | Tested: the difference is booked once and a refused change saves nothing. |
| The tool list shows who borrowed a tool | That history is only included with private details. |
| PDFs contain private details without asking | Tested with a project, accident, modification and sales dossier: no plate, VIN, seller, notes or amounts. |
| Editing a recurring expense abroad freezes or shifts payments | Tested up to 9 hours to both sides. |
| Face ID, navigation, memory and attachment cleanup | Read again, no new confirmed bug. Face ID and navigation can only be tested on an iPhone. |

## Theoretical risks, not changed

- Totals of cost lines are added without an overflow check. With the import limit of 10,000,000,000,000 cents per amount this needs hundreds of thousands of extreme records.
- The value of stock on hand is shown with a maximum of €100 billion. The app refuses to book such a value as used.

## Remaining limitations of round 2

- History that an earlier version already removed is not restored.
- A closed project from an earlier version can still have reserved parts. Open it and tap *Release reservation*.
- Labor and other costs of a converted project are changed in the maintenance record, not in the project.
- The limitations of round 1 still apply.

## Outstanding iPhone tests of round 2

- [ ] Set the last payment of a recurring expense to a date in the past: the total does not change; with *Also correct earlier payments* it does
- [ ] Delete a recurring expense with unpaid payments: both choices appear and do what they say
- [ ] Complete a project on a date before its start: a clear message, and the project stays open
- [ ] Cancelled project: no button to reserve or use parts
- [ ] Part that was used in deleted maintenance: only Archive is offered, with the explanation
- [ ] Dutch PDF: *Voertuiginspectie en onderhoud* above every page

# Round 3

A third audit of `main` after commit `55a44c3`, about stability and error handling. How it works now is described in [Error-Handling.md](../Error-Handling.md).

All eleven reported findings were confirmed by reading that code. Seventeen more were found. BG-047, BG-048 and BG-049 were also reproduced by running tests on the old code. Most others need a failure that the old code had no way to inject, so they were confirmed by reading and tested on the new code only.

## Results of round 3

| Check | Result |
| --- | --- |
| Tests on Linux | 313 of 313 pass: 268 existing and 45 new ones |
| Same tests with the clock in Amsterdam, Auckland and Los Angeles | Pass |
| Old backups of V0.1.0, V0.2.0 and V0.2.1, and all migrations | Pass; the schema stays at 12 and no migration changed |
| Type check of the screens | Passes against stand-ins for Apple's frameworks, not the iOS SDK |
| iOS build, simulator and iPhone | **Not done** |

No existing test was changed.

## Reported findings

| ID | Severity | Cause | Fix | Files | Regression test |
| --- | --- | --- | --- | --- | --- |
| BG-036 | High | AppModel published thirteen lists one by one while reading | Read everything first, then publish. On failure the previous complete state stays, marked as out of date; after a restore old data is not shown at all | `Domain/GarageReader.swift`, `App/AppModel.swift` | `testFailedRefreshNeverShowsAMixOfOldAndNew` (fails at every read), `testDataFromBeforeARestoreIsNeverShownAsCurrent` |
| BG-037 | Medium | A failed refresh after a commit looked like a failed save | Separate outcomes; a change on an out-of-date screen is refused after a refresh | `Domain/GarageReader.swift`, `App/AppModel.swift`, `Components/Components.swift` | `testSavedButNotRefreshedIsNotRepeated`, `testFailedAndCancelledChangesAreDifferentOutcomes`, `testWritesReportWhetherTheyWereCommitted` |
| BG-038 | High | `cached` stored the empty fallback after a failed read | Failures are kept apart from values. Older values are marked; without one the screen says *Cannot be read* | `Domain/GarageReader.swift`, `App/RootView.swift` | `testFailedReadIsNeverAnEmptyAnswer` |
| BG-039 | Medium | The submitted plan was remembered as if it had been applied | Wanted and applied are separate, the result is checked with iOS, retries are limited. Reopening the app already gave a new attempt before | `Domain/ReminderPlan.swift`, `App/AppModel.swift` | `testFailedPlanIsNotTreatedAsAppliedAndIsRetried`, `testSilentlyDroppedNotificationIsNoticed`, `testPermissionChangeAndRestartGiveNoDuplicates` |
| BG-040 | Medium | Loops added files one by one and only counted failures | Attachments saved with a form are one transaction; photos chosen in the strip report per file and retry only what is missing | `Domain/AttachmentImport.swift`, `Components/Photos.swift`, `Components/Documents.swift` | `testAttachmentBatchIsAllOrNothing`, `testPartialImportOnlyRetriesWhatIsMissing` |
| BG-041 | Low | `try?` around the translation | Reported and logged; tried again at the next start | `App/AppModel.swift` | `testFailedTranslationKeepsEverythingAndCanBeRetried` |
| BG-042 | High | A failed rollback was ignored, and the message still promised the old file. Hard to reach, because file names contain the time | Both errors are kept, the old file is never removed, and the message names it | `Database/Backup.swift` | `testFailedReplacementKeepsAUsableBackup` |
| BG-043 | Medium | Results of setting File Protection were ignored | The level is read back and a problem is logged without the file name | `Domain/FileProtection.swift` and all callers | `testFileProtectionFailuresAreReportedWithoutNames` |
| BG-044 | Medium | `background` returned nothing for busy, failed and cancelled alike, and nothing could be cancelled | Explicit results and a Cancel button for work that can stop safely | `Domain/GarageReader.swift`, `App/AppModel.swift`, `Database/Backup.swift` | `testBackgroundWorkHasOneClearOutcomeAndNeverStaysBusy`, `testCancelledBackupLeavesTheOldFileAndNoRemains` |
| BG-045 | Medium | Every error counted as a refusal, and provisional permission as no permission | Allowed, refused and technical error are separate, each with its own advice | `Services/ReminderService.swift`, `Domain/ReminderPlan.swift` | `testDeniedAndTechnicalErrorAreDifferent` |
| BG-046 | Low | `try?` made a read failure look like a missing inspection | *Not found* and *Cannot be read* with *Try again* | `App/AppModel.swift`, `App/RootView.swift` | None: screen code, checked by type check only |

## Additional findings

| ID | Severity | Cause | Fix | Files | Regression test |
| --- | --- | --- | --- | --- | --- |
| BG-047 | High | **Later changes could be lost.** If undoing a failed change also failed, the transaction stayed open. Later changes looked saved but disappeared when the app closed | The app undoes the open transaction first and saves nothing until that works | `Database/SQLite.swift` | `testFailedRollbackDoesNotSwallowLaterChanges`; old code reproduced |
| BG-048 | High | A missing or empty database file was silently replaced by a new empty database | The app recognises that it was used before and offers recovery | `Repositories/GarageStore.swift` | `testMissingOrEmptyDatabaseIsNeverReplacedSilently`; old code reproduced |
| BG-049 | High | If iOS removed checked files before the restore, the restore succeeded without those photos | The records and every file are checked again, against the checksums from the check | `Database/Backup.swift` | `testStagedFilesThatChangedOrVanishedAreNotRestored`; old code reproduced |
| BG-050 | Medium | A read error at start gave an empty plan, which removed every notification | No plan means that nothing changes | `App/AppModel.swift` | By reading; screen code |
| BG-051 | Medium | Erasing all data reported a failure although the records were gone, and ignored safety backups it could not list | Says what is erased and how many files are left | `Repositories/GarageStore.swift`, `Features/Settings/SettingsView.swift` | `testResetTellsExactlyWhatIsLeft` |
| BG-052 | Medium | Saving from an editor or checklist with old data could undo a newer change | Saving is refused until the data is read again | `Components/Components.swift`, `App/AppModel.swift` | `testSavedButNotRefreshedIsNotRepeated` for the shared rule; screens by type check only |
| BG-053 | Low | A vehicle that was saved but could not be read back gave *Not saved* | Only a failed save says so | `App/AppModel.swift` | By reading; screen code |
| BG-054 | Low | Extreme stock value and estimated fuel were cut off without a word, and cost lines were added without an overflow check | No amount instead of a wrong one | `Domain/Parts.swift`, `Domain/Trips.swift`, `Domain/CostLedger.swift` | `testTotalsAreCheckedInsteadOfCutOff` |
| BG-055 | Medium | Saving a backup did not tell that photos were already missing | The number is shown after saving | `Database/Backup.swift`, `Features/Settings/SettingsView.swift` | `testBackupListsMissingAttachments` |
| BG-056 | Low | Damage in a chosen backup was described as damage to the app's own database | Named as a problem of the file | `Database/Backup.swift` | `testDamagedBackupIsNotCalledADamagedDatabase` |
| BG-057 | Low | A failed release of the restored file could block every next restore | Released before a new attempt | `Database/Backup.swift` | `testRestoreThatFailsHalfwayChangesNothingAndCanBeRetried` |
| BG-058 | Low | Readable copies of opened documents stayed in the temporary folder | Removed at the next start | `Database/Backup.swift` | By reading |
| BG-059 | Low | The start-up error always said that no data had changed | Only what the app knows | `App/BosvoroGarageApp.swift` | By reading; screen code |
| BG-060 | Low | A damaged photo left an empty space in a PDF, and a failed report could leave a half file | *Photo damaged* is printed; the report is checked before it gets its name | `Services/PDFRenderer.swift` | Type check only |
| BG-061 | Low | Refreshing an open inspection could combine new chapters with old items | Both are read before they are shown | `App/AppModel.swift` | By reading; screen code |
| BG-062 | Low | Stopping an AutoScout24 import said that it was stopped, although the details were already filled in | Says what was filled in | `Features/Vehicles/ListingImportSection.swift` | By reading; screen code |
| BG-063 | Low | Safety backups that could not be listed were shown as *No safety backups* | Says that they could not be listed | `Database/Backup.swift`, `Features/Settings/SettingsView.swift` | `testUnreadableSafetyFolderIsNotAnEmptyList` |

## Reviewed without a bug in round 3

| Subject | Result |
| --- | --- |
| Downloads | A call always ends exactly once, also when cancelled or when the session stops. New: a code per kind of failure, and one retry for short interruptions |
| Dictionaries with unique keys, forced unwraps, `fatalError` | Only on primary keys, fixed values and programming errors. No crash was reachable with user data |
| Duplicate payments, stock below zero, project converted twice | Already refused in a transaction; tests from earlier rounds pass |
| Lock screen | Only a successful answer from iOS unlocks. New: a message per kind of failure |
| Password-protected PDFs | Storing them is allowed by design; the app now says that reports cannot show them |

## Remaining limitations of round 3

- Screens, notifications, Face ID, PDF drawing, File Protection and photo processing cannot run on Linux. Their code is type checked, and only the logic behind them is tested.
- Restoring and erasing cannot be cancelled once started.
- If the app is killed while files are being added, files without a record can stay. They are removed at the next deletion or restore.
- Exported files in the temporary folder stay until the next start.
- Recognising license plates in technical details covers Dutch plates only. Those details never contain input to begin with.
- A backup does not contain the error log.

## Outstanding iPhone tests of round 3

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
