# Audit 4: late modules, invoices, Autodoc, currencies and texts

December 26, 2026. The numbers are those of the cards on the private development board of the owner. Findings #87 to #95 came from a static audit with ChatGPT, #96 to #101 from an own audit.

> Tested on Linux with a simulated car. **No iPhone, camera, iOS SDK, adapter, car or real Autodoc page was used.** OBD2 stays in beta.

Every finding was checked in the code first; #87 to #94 and #100 were also reproduced by running the old code. None was rejected.

| # | Priority | Finding | Fix | Proof |
| --- | --- | --- | --- | --- |
| 90 | P0 | A module that first answered after service 03, 07 or 0A was never asked for its codes; "cleared and checked" could be wrong | The list is read once more when new modules appeared. Modules found even later make the scan incomplete | Two tests with a simulated car |
| 87 | P0 | Before clearing, a code of module A counted for the same code of a deleted row of module B | Each code of the scan needs its own saved row, with the same code and a module | Test: deleted, changed and without module; `04` is not sent |
| 88 | P1 | Notes contain "not completely read" and "not assessed"; editing the notes removed them | The form edits only your own text, and saving keeps both facts | Test |
| 92 | P1 | US units: a refill that rounds to 0.000 gallon divided by zero | The exact quantity is used | Test |
| 89 | P1 | `-£7.49` was read as £7.49 | Minus, brackets and `CR` with every common currency | Test with six currencies |
| 91 | P1 | An invoice in pounds became the same number in euros | Another currency is named in a warning and its prices stay empty | Test |
| 93 | P1 | The number of a recommended product linked the wrong product | Only title, heading and the product data of the page count | Test with invented pages; iPhone open |
| 94 | P1 | Scanning another box kept the Autodoc number of the previous one | Cleared when the product changes, kept for the same box | Test |
| 95 | P2 | "Saved" was shown when saving failed | Only after saving; otherwise a message and a second try | Code and type check; iPhone open |
| 96 | P1 | Address of the new page with the text of the previous one | Both are read at once, and unchanged text with a new address does not count | Test of the rule; iPhone open |
| 97 | P1 | US units: another kind of fuel changed the typed quantity and price | The numbers on the screen stay | Test |
| 98 | P2 | Own text such as "APK papers" was changed or translated | Only names of the app itself are translated | Test |
| 99 | P2 | Several texts stayed in English or in kilometers and °C | They follow the language and units. Records made earlier keep their text; the test report stays in English on purpose | Test |
| 100 | P2 | Yen with cents; `1,250` read in two ways | Decimals follow the currency, one rule for reading. Stored amounts do not change | Test |
| 101 | P2 | Changing the language locked the app again, and the message after erasing disappeared | The lock lives outside the screens that are rebuilt; the first screen shows the result | Type check; iPhone open |

## What stays open

- Everything on an iPhone, an adapter and a car, see [Testing](../Testing.md#device-checklist)
- A session that already lost its "incomplete" note cannot be recovered
- The note "not assessed" stays, also when you have judged the code as moderate yourself. Another severity counts as assessed
- An invoice without any currency sign is read in the currency of the app. `$` and `kr` cannot tell which dollar or krone is meant. Amounts without decimals, such as in yen, are not read
- Currencies with three decimals, such as the Kuwaiti dinar, are stored with two; a third digit other than 0 is refused
- The names of modules in technical details, such as "7E9 no answer", stay in English
