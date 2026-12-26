# Audit 5: six reported findings, checked one by one

December 26, 2026. Reference: commit `d189cf8`, after [audit 4](4-Modules-Invoices-and-Texts.md). The findings came from a static audit with ChatGPT. Each was first reproduced, or not, with a test on the unchanged code.

> Tested on Linux with a simulated car. **No iPhone, iOS SDK, Bluetooth adapter or car was used.** A simulation proves the logic of the app, not the behavior of a real adapter or car. OBD2 stays in beta.

| # | Finding | Result | Priority | Card |
| --- | --- | --- | --- | --- |
| BUG-01 | Module check before clearing | Confirmed, fixed | P0, was P1: OBD2 safety | #87 |
| BUG-02 | Ambiguous currency on invoices | Confirmed, fixed | P1 | #91 |
| BUG-03 | Old codes kept when a list is read again | Confirmed, fixed | P1 | #90 |
| BUG-04 | Price of a listing in another currency | False positive | None, was P1 | #100 |
| BUG-05 | Two ways of reading numbers | Confirmed, fixed | P2 | #100 |
| BUG-06 | Facts about a scan as sentences in the notes | Partly: one small defect fixed, the rest is a design improvement | P2 | #88 |

## BUG-01 – module check before clearing

- **Finding:** another module name, as long as it is not empty, passes the check before clearing
- **Validation:** confirmed. With the module changed, swapped between two rows or filled with spaces, the old code sent `04`. An empty module was already refused
- **Root cause:** `requireStored` only checked that the module was not empty
- **Files:** `Domain/OBDController.swift`
- **Fix:** when a scan is saved, the app remembers the row and the exact module text of every code. Clearing needs the same row, code and module. Changing the language, your notes or the severity makes no difference
- **Test:** `testClearingNeedsTheExactModuleOfEveryCode`: five wrong cases send no `04`, one allowed case sends it once. Passes
- **Remains:** a scan saved before the app was restarted never allows clearing; that was already so
- **Physical test:** change the module of a saved code by hand and check that the app refuses

## BUG-02 – ambiguous currency on invoices

- **Finding:** a line without a currency sign on an invoice with several currencies gets the currency of the app
- **Validation:** confirmed. The old code kept the price and only marked the line. The same happened with `$` on an invoice that also has CAD
- **Root cause:** if the app's own currency was anywhere on the invoice, every line without a sign counted as that currency; a shared sign always counted as your own
- **Files:** `Domain/PartInvoice.swift`, `Features/Workshop/PartInvoiceView.swift`
- **Fix:** with another currency on the invoice, only a clear sign of your own on the line itself keeps its price. All other prices stay empty, with the reason. If an invoice does not clearly say its currency anywhere, the app says which one it assumes
- **Fingerprints:** calculated before prices are emptied, as before. A test holds the values from before, so invoices you already added are still recognized
- **Test:** four tests in `Audit5Tests`: mixed currencies, shared signs, missing signs and fingerprints. Pass
- **Remains:** an invoice without any other currency is still read in the currency of the app, now with a message. Nothing is added before you have seen the lines
- **Physical test:** import a real invoice on the iPhone

## BUG-03 – old codes kept when a list is read again

- **Finding:** codes from the first reading stay when the list is asked again for a module that answered late
- **Validation:** confirmed. A pending code that the same module no longer gave was still shown as current. A stored code that was gone also counted for the check against the module's own counter, so a contradiction was not noticed
- **Root cause:** the second answer was added to the first, and the highest count was kept
- **Files:** `Domain/OBDSession.swift`, `Domain/OBDController.swift`, `Features/Diagnostics/OBDViews.swift`
- **Fix:** per service and module, a valid second answer replaces the first. No answer, busy, refused, damaged or a timeout changes nothing and leaves the scan incomplete. A code that is gone is kept apart as "seen once": on the screen, in the saved notes and in the test report. After clearing, such a code gives "not verified"
- **Test:** six tests in `OBDSafetyTests`: disappearing, new, unchanged, per service and module, six kinds of missing second answers, the counter, and after clearing. Pass
- **Remains:** an incomplete scan still blocks clearing. A list is read at most twice
- **Physical test:** only possible with a car in which a module answers late

## BUG-04 – price of a listing in another currency

- **Finding:** the check `currency == "EUR" || currencies != ["EUR"]` might let a foreign amount through
- **Validation:** false positive. That line only chooses the text of the message. The next check only accepts a page with euros and nothing else, and the first one refuses it when the app uses another currency. No case was found in which an amount got another currency
- **Files:** none changed in the app
- **Test:** `testAPriceIsOnlyUsedInItsOwnCurrency` holds this for five app currencies and twelve combinations of EUR, GBP, USD, CHF, PLN, mixed and missing signs. It also passes on the old code
- **Remains:** a listing is only read in euros, also when the app uses pounds and the price is in pounds. The field then stays empty. That is safe

## BUG-05 – two ways of reading numbers

- **Finding:** `Format.number()` and `Money.parse()` treat separators differently
- **Validation:** confirmed. `1.250.000`, `1 250,5` and `1’250.50` were a price but not a number. Arabic `١٬٢٥٠` was read as the number 1.25, and `١٢٫٥٠٠` as 12500 in a country with a decimal point
- **Root cause:** two separate sets of rules, and the Arabic separators were replaced by a point and a comma before the meaning was known
- **Files:** `Domain/Formatting.swift`
- **Fix:** one shared rule for thousands, `Format.ungrouped`. The Arabic thousands sign is only accepted in the right place, and the Arabic decimal sign becomes the decimal sign of the user
- **Different on purpose:** `1.250` is 1250 as a price in a country with a decimal comma, but 1.25 as a measurement. Prices have no minus sign. More decimals than the app stores is refused, never rounded
- **Test:** two tests in `Audit5Tests`, both for prices and measurements. Pass
- **Remains:** stored amounts are whole numbers and do not change. A measurement is stored as the text you typed; one typed with a thousands sign that was not understood before, now is. A price with a space in the wrong place is still accepted, see #113

## BUG-06 – facts about a scan as sentences in the notes

- **Finding:** "not completely read" and "not assessed" are stored as fixed sentences in the notes
- **Validation:** partly. Editing, backup and restore, all seven languages and older sessions keep them correctly, because the sentences are fixed English and never translated. One defect was real: if a sentence was in the notes twice, for example after editing an SQL file by hand, the second showed up as your own text
- **Root cause:** only the first one was taken out
- **Files:** `Domain/OBDSession.swift`
- **Fix:** all of them are taken out, and one is written back
- **No migration:** separate columns would be cleaner, but would add a new schema and make backups unusable in older versions, for no visible gain. Something for the next version that needs a migration anyway
- **Test:** `testMarkersSurviveBackupLanguageAndDuplicates`. Passes
- **Remains:** a session that lost its sentence before audit 4 cannot be recovered

## New findings, not fixed in this audit

Fixed in [audit 6](6-Costs-Archive-and-Units.md).

Found in an own search through the source code after these fixes. They are older than audit 4 and only reported, as the owner asked. #107 to #113 were reproduced with a test that is not part of the project; #114 and #115 were found by reading only.

| Card | Priority | Finding |
| --- | --- | --- |
| #107 | P1 | An invoice with a space or apostrophe for thousands, such as `1 249,00 €` or `CHF 1'249.00`, is read as 249.00 without a warning. Common in France, Poland, Sweden and Switzerland |
| #108 | P2 | Adding stock through an invoice to a part without a price does not fill in the price; use in maintenance then costs 0. A part with an old price keeps that price |
| #109 | P2 | Changing the next service in a maintenance record moves the due date, but not a reminder that was set for it |
| #110 | P2 | Comparing two scans looks at the code only. If two modules had the same code and one is gone, it says "still present" |
| #111 | P2 | The standard pre-trip checks keep the pressure unit from when the app was started. After switching units, bar or psi is wrong until a restart |
| #112 | P2 | Tread depth is always shown with a comma, also in a country with a decimal point |
| #113 | P2 | A price such as `12 50` or `12'50` is accepted as 1250 |
| #114 | P2 | "Erase all data" does not disconnect the adapter and leaves the last scan, with the vehicle identification number, on the scanner screen until the app is closed |
| #115 | P2 | After restoring a backup with another currency, payment reminders keep the old currency until the next change or until you return to the app |

In the part of the code that audit 4 changed, no other errors were found than those under BUG-01, BUG-02, BUG-03, BUG-05 and BUG-06.

## Results

| Check | Result |
| --- | --- |
| Core tests | 509: 507 passed, 0 failed, 2 only run on request |
| Those two on request | Both passed: five minutes of simulated live data in real time, and the export of texts to translate |
| Type check of the interface | Passed, against stand-ins for SwiftUI, UIKit and CoreBluetooth |
| Database | Schema 14, unchanged |
| iPhone, adapter and car | **Not done**, see the [checklist](../Testing.md#device-checklist) |
