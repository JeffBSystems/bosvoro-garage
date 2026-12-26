# Audit 6: seventeen findings from the own bug hunts

December 26, 2026. Reference: commit `a311edd`, after [audit 5](5-Currencies-and-Numbers.md). Cards #107 to #115 were found after the fixes of audit 5, #116 to #123 in a second search through the source code. All are fixed.

> Tested on Linux with a simulated car. **No iPhone, iOS SDK, Bluetooth adapter or car was used.** OBD2 stays in beta.

Unless noted otherwise, the regression tests are in `Audit6Tests.swift`. "Screen" means that the change itself is in a screen: its code passes the type check, but it still has to be tried on an iPhone.

| Card | Priority | Finding | Fix | Checked by |
| --- | --- | --- | --- | --- |
| #107 | P1 | `1 249,00 €` and `CHF 1'249.00` on an invoice were read as 249.00 | An apostrophe always means thousands. A space only with proof from the line itself, see below | Four tests |
| #108 | P2 | An invoice did not fill in the price of a part you already had | A missing price is filled in. Another price only when you choose it. Earlier work keeps its price | Test; the switch is a screen |
| #109 | P2 | A reminder stayed behind when the next service moved | It keeps the same number of days and the same time. If that would be in the past, it comes the next day | Test |
| #110 | P2 | Comparing two scans looked at the code only | Per module, if both scans name it. Typed names that have nothing in common prove nothing, so those are still compared by code | Test |
| #111 | P2 | Standard pre-trip checks kept bar or psi until a restart | The lists are made from the current units | Test |
| #112 | P2 | Tread depth always had a comma | Your own decimal sign, also in the input field | Test |
| #113 | P2 | `12 50` was read as 1250 | A space or apostrophe only counts per three digits | Test |
| #114 | P2 | "Erase all data" left the adapter connected and the last scan in memory | Refused while fault codes are being cleared; disconnects first, then forgets the scan and the traffic with the car | Test in `OBDSafetyTests`; the button is a screen |
| #115 | P2 | Payment reminders had the old currency after restoring a backup | The currency is read before the reminders are planned | Screen |
| #116 | P1 | A new record kept the mileage of the first vehicle after choosing another | The mileage changes too, unless you typed it yourself | Test for the rule; the form is a screen |
| #117 | P1 | Changing the price of a recurring expense took it out of the yearly estimate until the next payment | A series with earlier payments keeps counting, with the new price | Test, monthly and yearly |
| #118 | P2 | Recurring expenses of an archived vehicle kept adding costs | Archiving stops them and keeps what was paid, see below | Two tests; the question is a screen |
| #119 | P2 | "Erase all data" left exports, PDFs and shared documents in the temporary folder | They are removed as well, and counted if that fails | Test |
| #120 | P2 | A double tap on Start could make two pre-trip checks | Only the first tap counts | Screen |
| #121 | P2 | A tool could be set to "Lent out" without a name | The form no longer offers it, and saving refuses it | Test |
| #122 | P2 | The timeline showed liters to people who use gallons | The same text as everywhere else | Test |
| #123 | P2 | Names of standard checks were in English in the template editor | Shown in your language; an unchanged name keeps following the language | Test |

## Spaces on invoices (#107)

`1 249,00` can be 1249, or one times 249. The app tries every way to read the line and only accepts one that adds up: number times price is the total, with nothing left over. Two equal amounts count as price and total, but still ask you to check. If no way or more than one way is right, the price stays empty. That also happens with an article number that ends in digits right before a single price, such as `W 712 249,00`; it used to be filled in with a warning.

Invoices you added with an older version are still recognized: the whole text has the same control number, and the control number of the lines is also calculated the old way.

## Archived vehicles (#118)

- Archiving sets the last payment of running recurring expenses to today. The app asks first if there are any
- Nothing that was paid is removed. Payments that were still to be confirmed stay with the vehicle
- Taking a vehicle out of the archive does not start them again
- For vehicles that are already in the archive this happens once, at the first start or after restoring an older backup. Costs that were added since they were archived stay; the app does not know the date
- The dashboard, Workshop and the lists of all vehicles leave out defects, planned maintenance and active work of archived vehicles. With the vehicle itself everything is still there

## Results

| Check | Result |
| --- | --- |
| Core tests | 527: 525 passed, 0 failed, 2 only run on request |
| Those two on request | Both passed |
| Type check of the interface | Passed, against stand-ins for SwiftUI, UIKit and CoreBluetooth |
| Database | Schema 14, unchanged |
| iPhone, adapter and car | **Not done**, see the [checklist](../Testing.md#device-checklist) |
