# Architecture

```
SwiftUI views (Features, Components)
        │ reads state, calls actions
AppModel / InspectionSession / NavigationModel   (@MainActor, @Observable)
        │
GarageStore   (one lock, synchronous)  ──  Attachments/, SafetyBackups/
        │
SQLite (system library)
```

## Folders in `Sources/BosvoroGarage`

Names, logo shapes and file prefixes of the brand are in `Domain/Brand.swift`, the reusable views in `Components/Branding.swift`.

| Folder | Contents | Host-tested |
| --- | --- | --- |
| `Models` | Records and enums | yes |
| `Database` | SQLite wrapper, row coding, schema, SQL export/import, backup | yes |
| `Repositories` | `GarageStore`, the only access to database and photo files | yes |
| `Domain` | Reading for the screens, error log, progress, costs, schedules, template, OBD2 reference, report contents, ZIP | yes |
| `Network` | Downloader with limits, AutoScout24 link, RDW licence plate | yes, against a local server |
| `Services` | Photos, reminders, PDF drawing, lock, haptics | no |
| `App`, `Features`, `Components`, `DesignSystem` | Interface | no |

`Sources/BosvoroGarageLive` is the extension that draws live data on the Lock Screen and in CarPlay. It reads nothing itself: the app sends finished texts through ActivityKit. `Sources/GarageLive` holds the types that both share.

The same extension draws the widgets. While live data runs, the app (`Domain/OBDLiveWidget.swift`) also writes the last chosen values to `live.json` in the same folder, at most every five seconds with the app open and every two minutes in the background; a write that fails is tried again after five seconds, then ten, up to two minutes, and the file is removed if the final message cannot be written; the widget itself never talks to the adapter and works out alone when the values are no longer live. `OBDDemoDrive` is the invented drive of the simulated adapter: a pure function of time, so that the app can write ten minutes ahead for the widget. That never happens with a real car. After a lost connection `OBDController` makes a new connection with the same adapter and measures the same values again; reading and clearing are never repeated. The limits are in `OBDLiveLimits`; `OBDEngineWatch` belongs to the whole request, not to one connection. The app writes `widgets.json` into the folder of the App Group (`Domain/WidgetPlan.swift`), and only when something changed: names of cars, what is due, a day or a distance, and the texts in the language of the app. The extension works out the days itself, with one version for every night, and never opens the database. The choice of the user goes before everything: `WidgetSync.update` also takes away what was turned off if the garage cannot be read, and `GarageWidgetStorage.visibleLive` gives no live values while the widgets are off. xtool gives the App Group another name when it signs, so both look up the real name in the signing profile (`GarageWidgetStorage`). Without an App Group the widgets stay empty and the rest of the app works.

`Sources/CGarageSupport` holds the CRC-32 and SHA-256 code. `Sources/CSQLite` is only used by the Linux tests.

## Decisions

**One app target.** Xtool needs a single library product. With `BG_HOST_TESTS=1`, `Package.swift` builds only the platform-independent folders, so the same source files can be tested in WSL2.

**A lock instead of an actor.** `GarageStore` is synchronous and serialised by a lock. A status change is on disk before the tap has been handled, and fast consecutive taps cannot overtake each other. Backup, export and PDF creation run in background tasks. A backup only holds the lock while it takes a snapshot and hard-links the photos.

**The database leads.** `AppModel` only holds copies that it has read. Item changes update a single record; larger actions reload. `GarageReader` reads a complete snapshot before anything on screen changes, and remembers what could not be read.

**Errors.** One type, `GarageError`, with a stable code, advice and what happened to the data. They are kept in a local log without personal details. See [Error-Handling.md](Error-Handling.md).

**Mileage.** `MileageHistory` reads the readings from the records they belong to (`MileageBearing`); only readings entered by hand have their own table. Editing or deleting a record therefore always changes the history as well, and nothing can appear twice. `GarageStore.save` works out the current mileage again: the latest reading that raises no doubt, and never lower than the undated mileage from before the history.

**Scanning parts.** `CameraScanner` shows the camera of iOS and passes on texts and barcodes. `PartBarcode` checks and normalizes the code, `PartTextReader` suggests numbers, brand and kind, `PartScanSession` keeps two boxes apart, and `Part.matches` looks for the same part in the inventory; with more than one candidate the user chooses. There is no product database online: free ones do not know car parts well enough, and Autodoc has no public interface, so the app cannot look anything up by itself. `PartShopBrowser` shows the website of Autodoc inside the app; on a product page `PartShop.Page` takes the item number from the address, and only fills it in by itself when the EAN, or the brand with the article number, is on the page. `PartInvoiceReader` is a first version, tested with made-up lines; adjust it to the real layout when there is an invoice.

**Stock.** There is no stored balance. Stock is the sum of `stock_movements` minus the consumed `part_usages`; reserved is the sum of the reserved ones. Saving work replaces its usages, so saving twice or restoring a backup cannot deduct twice. Every change is checked against negative stock in the same transaction and written to `stock_log`. When a vehicle or work is deleted, its consumption becomes a normal stock-out; for work you can choose to put the parts back. Opening stock is only booked for a part without movements. A part with any history can only be archived.

**Notifications are worked out, not stored.** After every change the app makes the list of notifications that should exist and `ReminderSync` makes iOS match it. There is no second administration that can go out of step.

**Drafts.** Editors save unfinished input in `app_settings` under `draft.*` and restore it the next time the same editor opens. The draft includes the record it started from, so only changed fields are applied (`DraftMerge`). Tab, navigation path, filters and search text are kept in `UserDefaults`.

**Network.** Only `Network` uses the internet, after the user pastes a link, looks up a licence plate or chooses another currency. `PartShop` only makes the address with a part number for the web view. `Downloader` checks each address and redirect before connecting and counts the received bytes. `Listing` decides what is taken over and which fields need confirmation. Unknown JSON is read through `JSONTree`, where a missing or changed field is simply empty.

**Navigation.** `DriveCenter` ties it together and listens to the GPS only after the user turned navigation on. `DriveMeter` turns fixes into speed and drives, `RoadArea` finds the speed limit (nothing when it is not certain), and `DriveBook` keeps places, drives and records in one file outside the database and backups. If that file cannot be read, it is never overwritten: everything that is added or deleted goes in a file next to it (`PendingFiles`), one for each start of the app, and is merged as soon as the file can be read. `OBDHistory` works the same way. Only being in the same place after three minutes counts as standing still, so a tunnel does not. `DriveCenter` compares the clock with a counter that always goes on, and moves a drive along if the clock was changed. `DriveSensors` has the GPS and the voice of iOS, and `SpeedLimitService` asks the server. `SpokenSearch` decides when to listen and when to search; `SpeechInput` has the microphone and the speech recognition of iOS, and `MicrophoneQueue` makes sure that one attempt is completely off before the next one starts. Before everything is erased, `DriveCenter.halt()` stops all of this until `resume()`. `RoutePlanner` holds the search, the destination and the route in memory only. `AppleMaps` is the only file that talks to MapKit for places and routes and gives back plain values, so another provider can replace it. Nothing loads before the user turns navigation on, which needs every point of `NAVIGATION-TERMS.md` and the internet (`LegalConsent.turnOnNavigation`). The stored choice has the number of those terms in its name, so new terms turn navigation off. `InternetMonitor` only asks iOS if there is a connection and sends nothing; `InternetWatch` counts anything but a reported connection as none. If a file with places, drives or OBD2 history cannot be read, `PendingFiles` keeps changes in a file next to it. If that file is damaged, the older data stays hidden until the user chooses, because a deletion can be in it.

**The map page.** The search list lies over the map. While typing it only shows places from `DriveBook`; nothing is sent until the user taps Search. `MapIcon` holds the chosen icon as one text in the settings and the drawings as plain paths, made for this app and without the logo of a car maker. `MapIconCars` has an icon for each car; `OBDController.connectedVehicle` says which car the scanner is connected to, by the number that the car gave or else by the choice of the user. `MapPictures` keeps an own photo as a small PNG outside the database and backups, without the location of the photo. `MapLook` follows the camera, so that only the car is drawn again while the map turns.

**Guidance.** `RouteGuide` only calculates: it puts each GPS measurement on the line of the route, and says which turn comes, what to say and when the car has left the route. Each turn is announced at most three times, earlier when you drive faster. MapKit does not say if an instruction belongs to the begin or the end of a step, so `RouteGuide` compares the words left and right with the shape of the road. If MapKit answers in another language than the app, it uses its own words without street names. `DriveCenter` asks for a new route at most once every ten seconds, less often after errors, and keeps the old route until there is a new one. The GPS stays on in the background until you arrive, stop, or stand still for thirty minutes, and the background mode `audio` lets the voice go on. The microphone always stops when the app leaves the screen. The agreement of Apple for developers asks for a fixed sentence in the terms of apps with directions; it is in **Navigation and driving**. Apple Maps can still be opened.

**Exchange rates.** `ExchangeRateService` always downloads the same general lists, so the addresses never say which currencies or amounts it is about. `data-api.ecb.europa.eu` (about 30 currencies) comes first. currency-api, through `cdn.jsdelivr.net`, is for other currencies, if the bank fails, or if the bank is slow: its first answer can take ten to thirty seconds. So after one second the second source is asked as well, after two and a half seconds its rate is good enough, and after eight seconds the search ends. `RateTable` reads both, uses one list for both currencies and refuses rates of more than ten days old: the bank's list still has currencies that stopped years ago. It compares whole days, and a date that does not exist or is still to come never replaces a good rate. `RateCache` keeps the last list of each source in the caches folder of iOS, never which currencies someone chose. A saved rate is shown at once and checked again at each use; after six hours, or if the bank was not asked yet, the app quietly looks for a newer one. **Erase all data** removes the lists, remembers it if that fails, and tells downloads that are still busy not to save theirs: `RateCache.round` goes up at each full erase, under the same lock as saving. Nothing is converted before the user confirms: `CurrencyChangeForm` puts the rate, the currencies and the example in a fixed `CurrencyPlan` when it asks, and only that plan is carried out. The bank gives its last three days, because a rate between two currencies only uses a day that both have. If the connection drops, the answer of a source that was already asked still counts.

**Files of the user.** `FileCopy` reads every chosen file in pieces with a limit (`FileCopy.Limit`): first the size, then what really comes in, because a size can be missing, wrong or change. SQL can be 200 MB, documents and invoices 25 MB (`DocumentFile.read`), and a full backup what its archive format can hold.

**Haptics.** Every vibration goes through `Haptics` and `HapticGate`, which reads the setting each time. The switch of iOS always vibrates by itself, so with the setting off `AppToggleStyle` draws its own. A test looks for vibrations and prominent buttons in list rows that go around this.

**RDW.** `RDWService` sends only the plate to `opendata.rdw.nl` (open data, no key). `RDWVehicle` fills empty fields only; the RDW's APK date always wins. A plate of another brand fills in nothing. `RDWFill` removes the details of an earlier lookup when the plate turns out to be wrong.

**Languages.** The English sentence is the key: `tr("\(count) of \(total)")` looks up `{1} of {2}` in `Resources/Languages/<code>.json`. `\(n, "part", "parts")` becomes `{1|# part|# parts}`, and a translation has as many forms as its language needs (Arabic six). A missing key shows English; `TranslationTests` finds every text in the source and fails when one is not translated. Texts from the database or a fixed list go through `tr(known:)`; identifiers, file names and log entries are never translated.

**Country and units.** `Region.current` holds the country, language, units and currency. The country decides about the RDW, the name of the inspection (`APK` in every key and translation is replaced) and the Autodoc shop.

**Documents.** Receipts and invoices are attachments with the extension `.pdf` in the same table as photos, so no migration was needed and backups include them. `Attachment.isDocument` keeps the two apart.

**App signing.** `AppSigning` reads `ExpirationDate` from `embedded.mobileprovision` in the app, once per start: a new installation always restarts the app. It never assumes a number of days. A profile without a usable date gives **Unknown**, without a countdown or notifications; no profile at all is normal for the App Store and TestFlight. Devices, team and certificates in the profile are not kept, shown or logged. The notifications go through the same plan as all others and always keep a place in it. A plan can also be about one part: if the data cannot be read, `AppModel` only sends the signing part and all other notifications stay, and `Startup` does the same if the database does not open at all. `SignedContent` follows the structure of the signed package, so its contents can be in pieces or binary. `SigningReminders` keeps the choices, asks iOS what is really planned and shows that; the last tap counts, not the last answer. These notifications have a time in UTC, because in the night that the clock goes back one local hour comes twice. iOS decides whether and when a notification appears. The expiration date is part of their ID, so after signing again the old ones disappear by themselves, also those already shown.

**APK.** `ApkSchedule` works out the notifications from the APK date; nothing is stored except the chosen number of days. `AppModel` plans them again when a vehicle changes.

**Example photos.** Bundled with the app and linked to checks by template item ID. They are never stored in the database or in backups.

**Reminders.** `PlannedReminder` decides which notifications should exist. `ReminderSync` runs one round at a time and always continues with the newest plan.

**Lock screen.** It uses its own window so that it also covers open sheets. It appears as soon as the app becomes inactive. iOS performs the authentication, and the app stores no biometric data. The rules are in `LockPolicy`: only a successful result unlocks, including when no passcode is set.

**Liquid Glass.** Only native controls and APIs, such as `TabView`, `glassEffect` and the glass button styles. The system handles reduced transparency and contrast.

**Swift 6 language mode** is set for the app, the widgets and the tests, with the Swift 6.2 tools. Everything that touches the interface or the adapter runs on the main actor; CoreBluetooth uses the main queue, and the delegates are declared as `@MainActor` conformances. Do not silence the compiler: `nonisolated(unsafe)` only where iOS or the code itself guarantees the thread, with the reason next to it.

**Work off the screen** goes through `Offscreen.run`, or `BackgroundRunner` if it shows progress; a test finds a `Task.detached` elsewhere. Both stop when the caller stops, and both run inside `Region.during`: they keep the language, country and currency of the moment they started. `Region.current` and `Diagnostics.log` are behind a `Mutex`.

**The live data log** is the exception: `OBDLiveLog` has its own serial queue, because rows have to be written in order and the measuring must never wait for storage. At most 2,000 rows wait. More, or an error, stops the log with one message; measuring goes on. Stopping writes what was waiting first.

**Tasks that keep running** hold their owner weakly, end when it is gone, and are canceled in its `deinit`. Test the task itself (`await task.value`), not only that the owner is gone: a task with only a weak owner can wake up every second forever.

## Room for later

OBD2 sessions are independent of how the values arrive (`DiagnosticSession`, codes, measurements and monitors), and the Bluetooth adapter fills the same records. `OBDSession` only knows the protocol `OBDTransport`; CoreBluetooth and the simulated adapter both implement it. `OBDLine` handles one request at a time and sends nothing while it is unsure whether the adapter is in step; `OBDRequest` exists only for allowed commands. `OBDController` ties a connection to one vehicle and checks the database before clearing; `OBDLiveMonitor` keeps the age of each value and works with given times, so it can be tested without waiting. `OBDRecorder` only watches: it fills connection health, the connection history and the live data reports from what happens anyway, and never asks the car something. `OBDHistory` keeps them in one JSON file outside the database and outside backups, so V1.5 needed no migration. `OBDHardwareTest` gets the car through `OBDTestCar`, a small protocol without clearing or free commands. An incomplete scan is marked with a fixed sentence in the notes of the session, so the schema did not change. See [OBD2 with Bluetooth](OBD2-Bluetooth.md). All records have UUIDs, and editable ones have timestamps, which leaves room for a sync or Bosvoro Connect link. None of that is implemented.
