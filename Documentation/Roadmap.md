# Roadmap

The [public roadmap](https://trello.com/b/V2vGjYwX/bosvoro-garage-public-roadmap) shows which features are ideas, planned, in development, implemented or released, and a short card for each bug. This page has the thinking behind the features; nothing here is in the app, unless it says so. The bugs themselves are in [GitHub Issues](https://github.com/JeffBSystems/bosvoro-garage/issues).

## Before the next release

- Complete the [device checklist](Testing.md#device-checklist)
- Fix what that turns up, then publish the version as described in [Releases](Releases.md)

## Planned

### V1.0

Everything in the [changelog](../CHANGELOG.md) is built and tested on Linux. Still open: the [device checklist](Testing.md#device-checklist), and the [test with a real adapter](OBD2-Bluetooth.md#from-beta-to-final) before OBD2 can leave beta.

Choices that hold for everything that follows:

- One source for every fact. Mileage readings, costs and stock levels are worked out from the records they come from, so editing or restoring can never count something twice
- The fields of a record type are described once and used by the editor, the detail screen and the PDF
- New data gets its own migration, tested on data from an older version

"Built" means: in the source code and tested on Linux. It does not mean tested on an iPhone.

### Built, waiting for an iPhone

- **Exchange rates** – V1.5.1: looked up when you choose another currency, from the European Central Bank or an open project
- **Tools for the hardware test** – V1.5 (beta): the test itself, connection health, available values, live data reports, connection history and known adapters. See [OBD2 with Bluetooth](OBD2-Bluetooth.md#first-test-with-the-real-adapter)
- **Widgets** – V1.2, for the Home Screen and the Lock Screen: what is due next, for all cars or for one. See the [checklist](Testing.md#device-checklist)
- **Live data keeps going** – V1.4 (beta): in the background, on other screens and after a lost connection, and a demo that really drives
- **More widgets** – V1.3: live data (beta), tire pressure and oil at hand, and quick buttons. The small ones also fit in CarPlay with iOS 26
- **Live Activity** – V1.1, live OBD2 data on the Lock Screen and in CarPlay (beta)

### Planned

#### V1.6

Working title: Advanced Diagnostics & Vehicle Intelligence. **Designed, not built.** It starts after the [iPhone test of V1.5.30](Device-Test-V1.5.30.md) and the approval of the owner. No date. [The technical design](V1.6.md) says for each feature what is already in the app, what is missing, the database and the stages.

- **High priority:** live data graphs, comparing sessions, a viewer for freeze frames, voltage history, own live dashboards, a health overview, and more about fuel consumption
- **Medium priority:** export of measurements, maintenance schedules, tire history, timing belt or chain, a document center, total cost of ownership, and the remaining range
- **Low priority:** trip costs, and comparing cars to buy
- **Speed limits per country:** a file per country that you download before a trip, so that the limits also work abroad without internet. **Germany, Belgium and Poland** first. The Netherlands is already in the app since V1.5.30. This comes after a test drive with the Dutch limits

V1.5.30 already has the fault code library, a graph per live value, fixed dashboards and fuel consumption during a session. V1.6 adds keeping and comparing them. Comparing comes first: its calculations are ready and tested, but there is no screen yet. Nothing sends new kinds of commands to the car.

#### Without a version

This is going to be built. The version and the date are not yet confirmed.

- **iPad support** – with a layout that uses the larger screen
- **Older iOS versions** – one app that keeps Liquid Glass on iOS 26 and has the normal look on iOS 18. That adds the iPhone XR, XS and XS Max. For now only iOS 26 and up is supported
- **Android** – an app for Android phones and tablets. The current app is written for iOS, so this is a separate app; which Android versions it supports is not yet decided
- **CarPlay app** – all live data that the car gives (engine speed, temperatures, fuel, pressure, voltage and more) in an app of its own on the CarPlay screen, with a choice of layouts: big numbers, gauges, graphs and a full list. Only to look at. Apple also decides what may be shown, so the final look can differ. This is not a promise: Apple has to give special permission and review it, and can refuse. It can only come together with, or after, a version in the App Store. The Live Activity on the CarPlay Dashboard is something else and does not need this

### Later

1. **History check** – enter the result of a carVertical report: date, mileage readings, damage, theft and number of owners, with a warning when a mileage reading goes down
2. **Encrypted backups** – optional password; without it the backup cannot be opened.
3. **Reading Autodoc invoices precisely** – the first version is in V1.0; adjust it to the real layout when there is an invoice, and read scanned invoices too
4. **Web panel** – a complete web version connected to the app, that syncs your inventory, parts list and vehicles, with everything the app can do except OBD scanning. It needs a server, accounts and a safe way to sync, so it stays optional: the app keeps working offline without it
5. **License plate lookup in more countries** – where a government offers one. The United Kingdom (DVLA) needs a key, so a server or a key of your own; other countries are still to be looked into
6. **More shops** – next to Autodoc, for the inventory
7. **Translations checked by native speakers**, and more languages

A release tag follows only after the device checklist is complete.

## Ideas

- **Navigation, trips and automatic mileage** – since V1.5.20 the app plans a route, shows speed and speed limit, and records drives; since V1.5.30 it also guides you itself, with maps and routes of Apple. Still ideas: adding the distance to the mileage of a car. Speed camera warnings are not planned: there is no open source of data for them, and drivers may not use them in some countries, such as Germany. Measured distance is an estimate and never silently replaces the odometer. Not decided
- Choosing the car in the widget itself, so that you can have a widget per car. That needs App Intents data that only Xcode makes, and this app is also built without Xcode
- Sync between devices, possibly together with the web panel

## Bosvoro ecosystem

Future plans, not in the app. No architecture and no date have been decided.

- Finish the new name and logo in the app of **Bosvoro Connect**
- One visual identity for both products; see [Branding.md](Branding.md)
- Look into integration between Bosvoro Garage and Bosvoro Connect
- Look into whether both should become modules in one app
- Look into shared vehicle records and data from connected vehicles
- Look into optional synchronization and what backend that would need

Whatever is chosen, two things stay: Bosvoro Garage works on its own and offline, and the iPhone talks to the OBD2 adapter directly over Bluetooth, without a server or Bosvoro Connect.
