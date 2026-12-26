# Audit 3: clearing, parts and invoices

Reference: commit `b624945` with 437 tests, December 26, 2026.

> **The numbers BG-101 to BG-108 are used twice.** This list was given with its own numbers, but the [audit before it](2-OBD2.md) already had BG-101 to BG-108 for other findings. In tests, "ronde 2" means this document.

> Tested on Linux with a simulated car. **No iPhone, camera, iOS SDK, adapter or car was used.** OBD2 stays in beta.

## Results

| Check | Result |
| --- | --- |
| Given findings | 12 confirmed, 0 rejected. Each was checked on the old code first, by running it or by reading the source |
| Extra findings | 14, from the bug hunt before this and from the worldwide check |
| Tests | 462 of 463 pass (was 436 of 437); the other one runs only on request. Also in Amsterdam, Auckland and Los Angeles |
| Existing tests | None removed or weakened; one got an extra check |
| Type check of the screens | Passes against stand-ins for Apple's frameworks, not the iOS SDK |
| Schema 12 to 13 | A schema 12 database and SQL export with parts and stock are upgraded without loss (`testUpgradeFromSchema12KeepsEveryPart`). No migration changed and no new schema was needed |
| Old backups | V0.1.0, V0.2.0 and V0.2.1 still restore completely |

## Given findings

| ID | Severity | Before | Now | Test |
| --- | --- | --- | --- | --- |
| BG-101 | High | Clearing skipped the speed check when the car did not report speed; `04` was sent (run on the old code) | Speed must be reported and be 0, otherwise nothing is sent (`BG-OBD-015`) | testClearingNeedsAKnownSpeed |
| BG-102 | High | Different VINs from two modules counted as "not readable"; after a confirmation `04` was sent (run on the old code) | Own state; saving after confirmation, clearing never (`BG-OBD-018`). The VIN is now always read again before clearing, also when there was none | testConflictingNumbersBlockClearing, testANumberThatAppearsLaterNeedsANewScan |
| BG-103 | High | The same PDF twice doubled the stock (run) | The import remembers a checksum of the text and of the lines, in the same transaction. A repeat needs a choice (`BG-INVENTORY-004`) | testTheSameInvoiceIsNotBookedTwice, testAFailedImportIsNotRemembered, testImportedInvoicesAreRememberedAfterBackupAndRestore |
| BG-104 | High | `-7,49` added stock (run) | Returns, negative amounts and whole credit notes are never added; the lines are shown under "Left out" | testReturnsAndNegativeAmountsAreLeftOut |
| BG-105 | Medium | The old lines could be saved while a new file was loading (read) | Review, Add and choosing another file are off while reading | Screen logic: type check only |
| BG-106 | Medium | Page 31 and line 201 disappeared without a word (run and read) | Visible warnings, also for lines that are too long | testNothingIsLeftOutSilently |
| BG-107 | High | A Bosch number matched a Meyle part (run) | Another brand never matches. More than one candidate: the user chooses | testANumberOfAnotherBrandIsAnotherPart |
| BG-108 | Medium | Text of a second box was added to the first (read) | `PartScanSession`: asks "same box?", and asks for one box when it sees two EANs | testTwoBoxesAreNeverMixed, testSeveralBarcodesInView |
| BG-109 | Medium | Two parts could get the same barcode without notice (run) | Refused (`BG-INVENTORY-003`) unless the user chooses to share it; existing duplicates stay editable | testADuplicateBarcodeNeedsAChoice, testABarcodeStaysWithItsPart |
| BG-110 | Medium | A wrong value in a line that was switched off kept Add disabled (read) | Fields belong to a line; the error goes when the line goes. The same for removed used parts | testAWrongFieldOfARemovedRowNoLongerCounts |
| BG-111 | Medium | Six common GS1 forms were stored raw or not recognized (run) | A real GS1 reader: prefixes, separators, brackets, web addresses. An outer box keeps its own number | testGS1CodesInEveryForm, testRandomCodesNeverCrash |
| BG-112 | Low | Testing.md still said that only an earlier version was installed | Updated; the latest build is marked as not tested on an iPhone | Documentation |

## Extra findings

| ID | Severity | Before | Now | Test |
| --- | --- | --- | --- | --- |
| BG-113 | High | Vgate adapters with only channel `E7810A71…` were refused without a way to continue | Channel added, and an unknown channel can be confirmed. The identifiers come from public descriptions, not from an adapter in hand | testChannelChoice |
| BG-114 | Low | "Start over" kept the error of a wrong field | Fields are reset too | testAWrongFieldOfARemovedRowNoLongerCounts |
| BG-115 | Low | "TOTAL Quartz" oil was seen as the invoice total | Known product names of TOTAL are kept | testNamesAreNotQuantities |
| BG-116 | Medium | `HU 816 x` became 816 pieces and `M12 x 50` became 50 | A number is only a quantity when it fits the price or stands next to it | testNamesAreNotQuantities |
| BG-117 | Medium | A line with `1,250.50` was left out silently | Both notations are read; `1,250` alone is refused, not guessed | testAmountsInEnglishNotation |
| BG-118 | Medium | The same new product twice on one invoice became two parts | One part with both quantities | testTheSameNewProductTwiceIsOnePart |
| BG-119 | Medium | One in ten 8-digit article numbers was taken for an EAN-8 | Printed 8-digit numbers are article numbers, unless "EAN" is next to them | testNumbersThatLookLikeSomethingElse |
| BG-120 | Low | `036115561G`, `VW 06A115561B` and similar were not recognized | Patterns corrected | testNumbersThatLookLikeSomethingElse |
| BG-121 | Low | MOOG, BERU, SWAG and LUK in capitals were not recognized | Corrected | testShortBrandsInCapitals |
| BG-122 | Low | A scanned barcode was lost when the part was already known | A button to save it with the part | Screen: type check only |
| BG-123 | Low | The privacy text did not mention the Autodoc button | README and Architecture corrected | Documentation |
| BG-124 | Low | Searching `W712/95` did not find `W 712/95` | Search ignores spaces and signs in numbers | testSearchIgnoresSpacesInNumbers |
| BG-125 | Medium | With a Buddhist, Japanese or Islamic calendar on the iPhone, years, terms and the tire season were wrong; recurring costs could be refused | The app always calculates with the Gregorian calendar | testTheAppNeverUsesTheCalendarOfThePhone, testOtherCalendarsGiveOtherAnswers |
| BG-126 | Low | Digits of an Arabic, Persian or Hindi keyboard were refused | They are accepted | testDigitsOfOtherScripts |

## Error handling

New refusals have their own code and say that nothing changed. An import is one transaction: with a failure in any line there is no part, no stock and no remembered checksum. Checksums of invoices are kept in the settings of the database and travel with a backup; the text of the invoice is not stored. After restoring a backup from before the import, the invoice can be added again.

## Limits

- An invoice with other wording and other lines cannot be recognized as the same one. Two orders with exactly the same lines are asked about, although both may be right
- Finding returns and amounts depends on the text of the PDF. No real Autodoc invoice was available
- The scanner cannot see which text is on which box. With two boxes in view and only one barcode, it takes what it sees; check the fields before saving
- Clearing is now blocked for a few cars that do not report speed with the engine off. That is on purpose

## Which iPhones and countries

- **iPhone 11, iPhone SE (2nd generation) and newer**, because the app needs iOS 26. The iPhone XR, XS and XS Max stop at iOS 18 and cannot install the app
- **Works anywhere:** vehicles, maintenance, costs, parts, backups, and OBD2 for cars that support the standard
- **Netherlands only:** the RDW lookup, the APK and the Autodoc page (autodoc.nl). **AutoScout24:** Dutch site
- **Fixed for now:** euro, kilometers and English screens, with PDFs in English or Dutch. Plates with Latin letters only for the camera
