# Error handling

How Bosvoro Garage deals with errors: what the user sees, what is logged, and what happens to the data.

## Architecture

There is one error type, `GarageError` in `Database/GarageError.swift`. Every part of the app throws it or converts a system error to it with `GarageError.from`.

| Property | Meaning |
| --- | --- |
| `code` | Stable code such as `BG-DB-READ-001`. Category, severity, retry and recovery advice follow from it |
| `message` | Text for the user. **Never logged**, because it can name something the user entered |
| `detail` | Technical detail, such as the SQLite number. Never contains input, and is cleaned again before it is logged |
| `module`, `operation`, `date` | Where, during what, and when |
| `dataState` | Nothing changed, saved, partly saved, or needs recovery. Only filled in when the app knows for certain; otherwise the app says nothing about it |
| `isCancelled` | The user stopped it. Not an error and never logged |

An unknown error gets `BG-INTERNAL-001` instead of a code that only looks right.

| Type | Task |
| --- | --- |
| `GarageReader` | Reads one complete snapshot for the main screens. If any part fails, the previous snapshot stays and is marked as out of date |
| `OperationOutcome` | Saved, saved but not refreshed, failed, cancelled, or refused because the screen was out of date |
| `BackgroundRunner` | One heavy operation at a time, with a result for finished, failed, cancelled and busy |
| `ImportReport` | Result per file, with exactly the files that still have to be added |
| `ReminderSync` | Keeps the wanted and the applied notifications apart |
| `ErrorQueue` | Alerts wait for each other; a new one never replaces the one on screen, and serious ones go first. Every window that uses the model has `showsErrors()`; only the top one shows the alert, because iOS does not show one from a window below it |
| `EraseStore.swift` | Erasing everything. What is left is kept in `erase-incomplete.json` (only names the app makes itself), so the app still knows after a restart. A retry never removes anything newer than the erase. Saved exchange rates are one of the parts since V1.5.8 |
| `DiagnosticsLog` | The local log |

## What the user sees

| Situation | Presentation |
| --- | --- |
| Input that is not possible | Red text at the field; saving is off |
| Small problem inside a screen | Text next to the button, with advice |
| A change that failed | Alert with what happened to the data and what to do |
| Saved, but the screen could not be refreshed | Banner: your change was saved, do not enter it again |
| Older data on screen | Banner *Out of date* with *Try again* |
| Nothing could be read | *Cannot be read* instead of an empty list or €0 |
| Part of a batch failed | Numbers added and not added, and a button for only the remaining files |
| Data replaced but unreadable | The app shows only that message and *Try again*; the old data is never shown as current |
| Database damaged or missing at start | Recovery screen. The app never starts with an empty database by itself |

## Severity

| Level | Meaning |
| --- | --- |
| Info | Expected situation, such as wrong input or no internet |
| Warning | Something is not complete, but the app works |
| Error | The action failed |
| Critical | Data needs attention before you continue |

## Recovery and retry

- **Changes are never repeated automatically.** A change runs at most once per tap.
- While the screen is out of date, a change is refused and the app refreshes first. This prevents a double entry after a save that could not be shown, and prevents old values from overwriting newer ones. For the same reason an editor cannot save when data could not be read while it was open.
- All changes are transactions. If undoing a failed change also fails, the app saves nothing more until the undo works.
- Downloads are repeated **once**, and only when the connection dropped or the website answered 502, 503 or 504. They only read, so repeating is safe.
- Notifications are tried again after a later change, at most three times, and again when the app is reopened. Fixed identifiers prevent duplicates.
- Translating old inspections is one transaction and is tried again at the next start.
- Checking a file, making a backup and exporting can be cancelled. Restoring and erasing cannot, because they must finish completely.
- Replacing a backup file renames the old one first. If the new one cannot be placed, the old one is put back; if that fails too, it stays under the name `…-previous.zip` and the message says so.

## Error log and privacy

**Settings › Diagnostics & Error Log** shows the entries, with search, filters, copy, share and clear.

- The log stays on the iPhone, in `diagnostics.json` next to the database. The app sends it nowhere; only you can share it.
- At most 500 entries, 90 days and 2 MB. The same error within five minutes is counted instead of added. Older entries disappear by themselves.
- An entry has the time, severity, code, module, operation, a fixed description, cleaned technical details, app version and schema version.
- Not in the log: the message shown to the user, input, license plates, VINs, names, notes, file names, links, SQL and file contents. `Redaction` also removes anything that looks like one of these from the technical details.
- Wrong input, cancelling and "busy" are not logged.
- If the log cannot be written, the app keeps working, the screen says that the log is not saved, and that failure is not logged itself.
- If an existing log cannot be read yet, for example because the iPhone is locked, it is left alone. New lines wait in memory and are joined with it later.
- Erasing all data also clears the log. If that fails, a later attempt removes only lines from before the erasing. The log is not part of a backup.

The log uses iOS File Protection, like the database, attachments, safety backups and temporary files. After setting it the app reads the level back; if it is not right, that is logged as `BG-STORAGE-004` without the file name. **File Protection only works on this device. It does not encrypt a backup or PDF that you save or share elsewhere.**

## Errors that are ignored on purpose

| Where | Reason |
| --- | --- |
| Closing a file after reading or writing (`ZipArchive`, `SQLDump`) | Writing itself reports errors, and a backup is read back completely before it counts |
| Trying types one by one (`JSONTree`, `DraftMerge`) | Not fitting is the normal answer; the next type follows |
| Photos of a listing (`ListingService`) | One broken photo must not stop the rest; the number that is missing is shown |
| Saved navigation, example photos, report names | Fallback is the start screen, no example or the English name. The bundled files are checked by tests |
| Draft that cannot be merged (`DraftMerge`) | The window says that the draft could not be restored |
| Listing old temporary files at start | Tried again at the next start |
| Files of the log itself | A log must never cause a new error |
| Revision of a procedure | The screen says that this revision cannot be read |
| `fatalError` in `RowCoding` | Only reachable with a record type that a programmer defined wrongly, never with user data |

Removing a file that is no longer needed goes through `Diagnostics.tidy`: it never stops the action, but a failure is logged.

## Tests with injected faults

`FaultInjectionTests.swift` lets a chosen SQL statement, file move or removal fail and then checks the outcome, the stored data, recovery, and that a retry gives no duplicates. It also covers a really full, busy and read-only database. `ErrorArchitectureTests.swift` covers the codes, the alerts, the log and what must not be in it, and checks that this document lists every code.

## Codes

A code never gets another meaning.

| Code | Module | Severity | Retry | Meaning | Advice |
| --- | --- | --- | --- | --- | --- |
| `BG-DB-OPEN-001` | Database | Error | Yes | The database could not be opened. | Unlock your iPhone, check the free storage and try again. |
| `BG-DB-READ-001` | Database | Error | Yes | Reading from the database failed. | Try again. If it keeps failing, restart the app. |
| `BG-DB-WRITE-001` | Database | Error | Yes | Writing to the database failed. | Check the free storage and try again. |
| `BG-DB-BUSY-001` | Database | Warning | Yes | The database was busy. | Wait a moment and try again. |
| `BG-DB-CORRUPT-001` | Database | Critical | No | The database file is damaged. | Restart the app. It then offers to set the damaged database aside, so you can restore a backup. |
| `BG-DB-MISSING-001` | Database | Critical | No | The database file is missing or empty. | Set it aside and restore your latest backup. |
| `BG-DB-RECORD-001` | Database | Critical | No | A record in the database cannot be read. | Restart the app. It then offers to set the database aside, so you can restore a backup. |
| `BG-DB-READONLY-001` | Database | Error | Yes | The database is read-only right now. | Unlock your iPhone, restart the app and try again. |
| `BG-DB-CONSTRAINT-001` | Database | Error | No | The database refused a value that breaks a rule. | – |
| `BG-DB-REFERENCE-001` | Database | Warning | No | The vehicle or item a record belongs to no longer exists. | – |
| `BG-DB-ROLLBACK-001` | Database | Critical | Yes | A failed change could not be undone right away. | Restart the app before you continue. The unfinished change is not kept. |
| `BG-VALIDATION-001` | Validation | Info | No | The input was not accepted. | – |
| `BG-VALIDATION-002` | Validation | Info | No | This is not possible in the current state. | – |
| `BG-VALIDATION-003` | Validation | Warning | No | The item no longer exists. | – |
| `BG-VALIDATION-004` | Validation | Warning | No | The data on screen was out of date. | Check what is on screen now and make the change again. |
| `BG-STORAGE-001` | Storage | Error | Yes | There is not enough free storage. | Free up space and try again. |
| `BG-STORAGE-002` | Storage | Error | Yes | A file could not be read. | Try again. |
| `BG-STORAGE-003` | Storage | Error | Yes | A file could not be written. | Check the free storage and try again. |
| `BG-STORAGE-004` | Storage | Warning | Yes | iOS file protection could not be confirmed for a file. | Restart the app while your iPhone is unlocked. |
| `BG-STORAGE-005` | Storage | Warning | Yes | A file that is no longer needed could not be removed. | – |
| `BG-BACKUP-001` | Backup | Error | No | The backup could not be made. | – |
| `BG-BACKUP-002` | Backup | Error | Yes | The new backup could not replace the old one. The old one is back in place. | Check the free storage and try again. |
| `BG-BACKUP-003` | Backup | Critical | No | The old backup could not be put back under its own name. It still exists. | Rename the file mentioned above before you make a new backup. |
| `BG-RESTORE-001` | Restore | Error | No | The backup file did not pass the checks. | Choose another backup. |
| `BG-RESTORE-002` | Restore | Warning | No | The file was made by a newer app version. | Update the app first. |
| `BG-RESTORE-003` | Restore | Error | No | The checked files changed before they were restored. | Choose the backup file again. |
| `BG-RESTORE-004` | Restore | Critical | Yes | The data was replaced but cannot be read. | Try again. Your previous data is in Safety backups. |
| `BG-RESTORE-005` | Restore | Critical | No | Setting the database aside failed halfway. | Do not delete the app. The files are still on this device. |
| `BG-RESTORE-006` | Restore | Error | Yes | The records are erased, but some files are left. | Tap Try again to remove the rest. You do not have to erase everything again. |
| `BG-MIGRATION-001` | Migration | Error | No | The database was made by a newer app version. | Update the app first. |
| `BG-MIGRATION-002` | Migration | Warning | Yes | The fixed texts of older inspections could not be translated. Results and notes are unchanged. | The app tries again at the next start. |
| `BG-IMPORT-001` | Import | Warning | No | The imported content was not recognised. | – |
| `BG-IMPORT-002` | Import | Warning | Yes | A part of the files could not be added. | – |
| `BG-EXPORT-001` | Export | Error | Yes | The export failed. | Check the free storage and try again. |
| `BG-EXPORT-002` | Export | Warning | No | There is too much data for one SQL file. | Make a full backup instead. |
| `BG-NETWORK-001` | Network | Info | Yes | There was no internet connection. | Check your connection and try again, or fill in the details yourself. |
| `BG-NETWORK-002` | Network | Warning | Yes | The website did not respond in time. | Check your connection and try again, or fill in the details yourself. |
| `BG-NETWORK-003` | Network | Warning | Yes | The website could not be reached. | Check your connection and try again, or fill in the details yourself. |
| `BG-NETWORK-004` | Network | Error | No | The secure connection could not be verified. | Use another network, and check the date and time of your iPhone. |
| `BG-NETWORK-005` | Network | Warning | No | The website refused the request. | – |
| `BG-NETWORK-006` | Network | Info | No | The page no longer exists. | – |
| `BG-NETWORK-007` | Network | Warning | Yes | The website returned an error. | Check your connection and try again, or fill in the details yourself. |
| `BG-NETWORK-008` | Network | Warning | No | The website gave an unexpected response. | – |
| `BG-NETWORK-009` | Network | Warning | No | The website sent too much data. | – |
| `BG-NETWORK-010` | Network | Warning | No | A link pointed to an unknown or unsafe address. | – |
| `BG-NETWORK-011` | Network | Warning | Yes | The connection was lost. | Check your connection and try again, or fill in the details yourself. |
| `BG-NETWORK-012` | Network | Warning | No | The website received too many requests. | Wait a while before you try again. |
| `BG-NETWORK-013` | Network | Warning | Yes | The website was temporarily unavailable. | Check your connection and try again, or fill in the details yourself. |
| `BG-AUTH-001` | Authentication | Warning | No | No device passcode is set. | Set a passcode in the Settings app first. |
| `BG-AUTH-002` | Authentication | Warning | Yes | Unlocking was not successful. | – |
| `BG-AUTH-003` | Authentication | Warning | Yes | Biometric unlocking is locked. | Unlock with your device passcode. |
| `BG-AUTH-004` | Authentication | Error | Yes | iOS could not check who you are. | Try again. If it keeps failing, restart your iPhone. |
| `BG-PERMISSION-001` | Permissions | Info | No | Notifications are off for this app. | Allow them via Settings > Notifications > Bosvoro Garage. |
| `BG-PERMISSION-002` | Permissions | Info | No | The app has no access to the camera. | Allow it via Settings > Privacy & Security > Camera. |
| `BG-PERMISSION-003` | Permissions | Info | No | The app has no access to Bluetooth. | Allow it via Settings > Privacy & Security > Bluetooth. |
| `BG-PERMISSION-004` | Permissions | Info | No | The app has no access to your location. | Allow it via Settings > Privacy & Security > Location Services. |
| `BG-PERMISSION-005` | Permissions | Info | No | The app has no access to the microphone or speech recognition. | Allow both via Settings > Apps > Bosvoro Garage. |
| `BG-NOTIFY-001` | Notifications | Warning | Yes | iOS could not ask for permission because of a technical error. | Try again later. Your notification setting was not changed. |
| `BG-NOTIFY-002` | Notifications | Warning | Yes | Some notifications could not be scheduled. | The app tries again when you reopen it. |
| `BG-INVENTORY-001` | Inventory | Info | No | There is not enough stock. | – |
| `BG-INVENTORY-002` | Inventory | Info | No | A part with a history cannot be deleted. | – |
| `BG-INVENTORY-003` | Inventory | Info | No | Another part already has this barcode. | Remove the barcode, or choose to use it for both parts. |
| `BG-INVENTORY-004` | Inventory | Info | No | This invoice looks the same as one that was added before. | Check the stock history before you add it again. |
| `BG-FINANCE-001` | Finance | Warning | No | An amount is too high to calculate with. | – |
| `BG-FINANCE-002` | Finance | Info | No | The amounts do not match each other. | – |
| `BG-FINANCE-003` | Finance | Info | No | This payment was already recorded. | – |
| `BG-ATTACH-001` | Attachments | Warning | No | The file cannot be used as a photo or document. | Choose another file. |
| `BG-ATTACH-002` | Attachments | Info | No | The file is too large. | – |
| `BG-ATTACH-003` | Attachments | Error | No | The file of a photo or document is missing. | It may still be in an older backup. |
| `BG-ATTACH-004` | Attachments | Info | No | The PDF is protected with a password and cannot be included in reports. | Add a copy without a password if you want it in a report. |
| `BG-PDF-001` | PDF generation | Error | Yes | The PDF could not be made. | Check the free storage and try again. |
| `BG-NAV-001` | Navigation | Error | Yes | The data for this screen could not be read. | Try again. |
| `BG-NAV-002` | Navigation | Info | No | No route was found. | Choose another destination. |
| `BG-NAV-003` | Navigation | Warning | Yes | Apple Maps could not be reached. | Check your connection and try again. |
| `BG-NAV-004` | Navigation | Info | Yes | The location of the iPhone could not be found. | Go outside or wait a moment, and try again. |
| `BG-NAV-005` | Navigation | Info | Yes | The iPhone could not listen. | Check that dictation is on under Settings > General > Keyboard, and try again. |
| `BG-BACKGROUND-001` | Background operations | Info | Yes | Another operation is still running. | Wait until it is finished. |
| `BG-BACKGROUND-002` | Background operations | Info | Yes | The operation was stopped. | – |
| `BG-OBD-001` | OBD2 adapter | Info | Yes | Bluetooth is off or not available. | Turn on Bluetooth and try again. |
| `BG-OBD-002` | OBD2 adapter | Warning | Yes | The adapter could not be reached. | Plug the adapter in, switch the ignition on and close other apps that use the adapter. |
| `BG-OBD-003` | OBD2 adapter | Warning | Yes | The connection with the adapter was lost. | Stay close to the car and connect again. |
| `BG-OBD-004` | OBD2 adapter | Warning | Yes | The adapter did not answer in time. | Unplug the adapter, wait ten seconds, plug it in and connect again. |
| `BG-OBD-005` | OBD2 adapter | Error | No | The device does not behave like an ELM327 adapter. | Choose another device in the list. |
| `BG-OBD-006` | OBD2 adapter | Warning | Yes | The car did not answer. | Switch the ignition on, wait a few seconds and try again. |
| `BG-OBD-007` | OBD2 adapter | Warning | Yes | The communication with the car was disturbed. | Check that the adapter is fully plugged in and try again. |
| `BG-OBD-008` | OBD2 adapter | Warning | No | The car does not support this request. | – |
| `BG-OBD-009` | OBD2 adapter | Warning | Yes | An answer from the car was incomplete or unreadable. | Try again. |
| `BG-OBD-010` | OBD2 adapter | Warning | Yes | The car or the app refused this in the current state. | Switch the engine off and leave the ignition on. |
| `BG-OBD-011` | OBD2 adapter | Error | No | Clearing fault codes was not confirmed. | Read the fault codes again before you do anything else. |
| `BG-OBD-012` | OBD2 adapter | Warning | Yes | The app and the adapter were no longer in step, so the connection was closed. | Unplug the adapter, wait ten seconds, plug it in and connect again. |
| `BG-OBD-013` | OBD2 adapter | Warning | Yes | The adapter restarted during use. | Check that it is fully plugged in and connect again. |
| `BG-OBD-014` | OBD2 adapter | Info | No | This device is not a known type of OBD2 adapter. | Only continue if you are sure that this is your OBD2 adapter. |
| `BG-OBD-015` | OBD2 adapter | Warning | No | It could not be established that the engine is off and the car stands still. | Use another scanner to clear the fault codes of this car. |
| `BG-OBD-016` | OBD2 adapter | Warning | No | The connected car is not confirmed as this vehicle. | Open the right vehicle, or correct its vehicle identification number. |
| `BG-OBD-017` | OBD2 adapter | Warning | No | The original scan is not saved with this vehicle. | Save the scan first. |
| `BG-OBD-018` | OBD2 adapter | Warning | No | The modules of the car report different vehicle identification numbers. | A module may have been replaced. Have this checked, and use another scanner to clear the fault codes. |
| `BG-OBD-019` | OBD2 adapter | Info | No | The OBD2 scanner is turned off. | Turn it on in Settings > OBD2 scanner, after accepting the conditions. |
| `BG-OBD-020` | OBD2 adapter | Warning | Yes | The fault codes were not completely read, so nothing was cleared. | Read the car again and save the new scan. |
| `BG-OBD-021` | OBD2 adapter | Info | No | Safe mode is on, so fault codes cannot be cleared. | Turn safe mode off in Settings > OBD2 scanner if you really want to clear them. |
| `BG-INTERNAL-001` | Unexpected internal errors | Error | Yes | Something unexpected went wrong. | Try again. If it keeps failing, restart the app. |
| `BG-INTERNAL-002` | Unexpected internal errors | Critical | No | A file that belongs to the app is missing or invalid. | Install the app again. Make a backup first. |
