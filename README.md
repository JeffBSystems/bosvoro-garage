<p align="center">
  <img src="Branding/png/bosvoro-garage-banner.png" alt="Bosvoro Garage – Your vehicle. Under control. – A Bosvoro Automotive product – Made by JeffB Systems. Three screens of the app: an inspection, live data from a simulated adapter, and maintenance" width="100%">
</p>

<h1 align="center">Bosvoro Garage – open-source car maintenance and OBD2 app for iPhone</h1>

<p align="center">
  The iPhone app for your cars: maintenance, costs, parts, inspections and OBD2 diagnostics.<br>
  Offline, without an account, ads or tracking.
</p>

<p align="center">
  <b>V1.5.30</b> · iPhone with iOS 26 · SwiftUI and SQLite · <a href="LICENSE">GPL-3.0</a> · 7 languages
</p>

<p align="center">
  <a href="https://github.com/JeffBSystems/bosvoro-garage/releases"><img src="https://img.shields.io/github/downloads/JeffBSystems/bosvoro-garage/total?label=downloads&color=0A66FF" alt="Number of downloads of all releases, counted by GitHub"></a>
  <a href="https://github.com/JeffBSystems/bosvoro-garage/releases/latest"><img src="https://img.shields.io/github/downloads/JeffBSystems/bosvoro-garage/latest/total?label=latest%20release&color=0A66FF" alt="Number of downloads of the latest release, counted by GitHub"></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#install">Install</a> ·
  <a href="#obd2-adapter">OBD2 adapter</a> ·
  <a href="#your-data-and-privacy">Privacy</a> ·
  <a href="#terms-and-liability">Terms</a> ·
  <a href="#good-to-know">Good to know</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://trello.com/b/V2vGjYwX/bosvoro-garage-public-roadmap">Roadmap</a> ·
  <a href="https://github.com/JeffBSystems/bosvoro-garage/issues">Issues</a>
</p>

---

## Why Bosvoro Garage

- **Everything about a car in one place**, from the day you go and look at it until the day you sell it
- **It stays yours.** Your data is on your iPhone and in the backups you make
- **It doesn't pretend.** A scan that is incomplete is shown as incomplete, and a cost is counted once

> **Status:** the app runs on an iPhone, and its logic is covered by automated tests. Not every screen has been checked on a real device yet, and the connection with an OBD2 adapter is in **beta**: connecting, live data and reading codes worked in the first tests with one adapter and one car, and everything else has only been tested with a simulated car. See [what has been tested](Documentation/Testing.md).

> **Follow the project:** the [roadmap](https://trello.com/b/V2vGjYwX/bosvoro-garage-public-roadmap) is public. Everyone can open it, without an account, to see new ideas, what is planned, what is being built, what is finished, and which bugs are open or patched.

## Features

| Your cars | |
| :--- | :--- |
| **Vehicles** | Details, photos, documents, labels, archive, search and comparison. Fill in a new one from an AutoScout24 link or a license plate, and scan the VIN with the camera |
| **Specifications and tires** | Oil, pressures and torques at hand. Tire sets with tread depth, age, kilometers and when to switch |
| **Mileage history** | Every reading in one list with a chart, averages and warnings |
| **Timeline** | Everything that happened to a car, by date, with the total costs |
| **Accidents and modifications** | Damage, repairs and claims. Parts you installed, removed or still want |

| Buying and checking | |
| :--- | :--- |
| **Purchase inspection** | 24 sections and 320 checks with explanations, example photos, notes, measurements and repair costs |
| **Red flags and defects** | Critical findings stay visible. The decision is always yours |
| **Pre-trip checks** | A quick look before you drive or a complete check before a long journey |
| **Technical inspection** | APK, MOT, HU and others by country, with the days left and a reminder |

| Maintenance and workshop | |
| :--- | :--- |
| **Maintenance** | Several jobs in one service, history, intervals by date or mileage, reminders, receipts and invoices |
| **Parts** | Stock, reservations, minimum and value. Scan the barcode of a box, read parts from a PDF invoice, or search a part on Autodoc |
| **Tools** | Where a tool is, who borrowed it and when it needs an inspection or calibration |
| **Procedures and projects** | Your own step-by-step instructions, and repairs with tasks, parts, budget and photos |

| At a glance | |
| :--- | :--- |
| **Widgets** | What is due next for your cars, tire pressure and oil at hand, quick buttons and the last live data, on the Home Screen, the Lock Screen and in CarPlay *(not yet tried on an iPhone)* |
| **Reminders** | Notifications for APK, maintenance, payments, tires and more, made on your iPhone |
| **Navigation** | Spoken directions in the app with the speed limit (or why there is none), your speed, your own car as icon, traffic and a new route if you leave it. Your drives and records are kept on your iPhone |
| **App Signing** | Until when iOS opens the app, with a warning and notifications before the signing expires |

| Costs and reports | |
| :--- | :--- |
| **Fuel and expenses** | Consumption, recurring payments, cost per kilometer and an estimate per year |
| **PDF reports** | Inspection, maintenance, costs or a sales dossier for a buyer, in every language of the app |

| Diagnostics | |
| :--- | :--- |
| **Fault codes** | Type them in, or read stored, pending and permanent codes with a Bluetooth adapter *(beta)* |
| **Fault code library** | More than 950 general codes with their meaning, possible causes and checks, offline and in 7 languages. Codes of a maker are only named as such |
| **Live data** | Follow up to 59 values while they change, as far as your car gives them, in groups with a search field and fixed dashboards. Tap a value for its graph, lowest, highest and average. Fast values come first, in three speeds to choose from *(beta)* |
| **Calculated values** | Boost pressure, engine torque and power, and fuel consumption, always apart from what the car measured *(beta, not yet tried with a real car)* |
| **The car's own tests** | The last results of the tests that the car does on its own exhaust and fuel systems, with the limits of the maker *(beta, not yet tried with a real car)* |
| **Transmission** | P / N or D / R of an automatic, and the current gear, if your car gives them *(beta; the first real car did not)* |
| **Hardware test** | See step by step what works with your adapter and car; it only reads *(beta, not yet tried with a real adapter)* |
| **Connection and reports** | Connection health, which values your car really gives, a report after live data, the connection history and known adapters, kept apart for each vehicle *(beta)* |
| **Lock Screen and CarPlay** | Up to four live values of your choice as a Live Activity, also while the app is in the background, only to look at *(beta, not yet tested during a whole drive)* |
| **Safe mode** | On by default: the scanner only reads, and fault codes cannot be cleared. Turning it off asks twice, and for Face ID if the app lock is on *(beta)* |
| **Clearing** | Only with safe mode off, after saving and a confirmation, with the engine off and the car standing still *(beta)* |

The OBD2 scanner is **off by default**. You turn it on under **Settings > OBD2 scanner**, after accepting its [conditions](#terms-and-liability).

The app can read a car and clear fault codes. It **cannot** program, code or control anything in the car.

### Languages and countries

English, Dutch, German, French, Polish, Russian and Arabic (right to left). Metric, UK or US units, and your own currency, with all amounts converted when you change it. The translations still have to be checked by native speakers; corrections are welcome.

| Service | Works with |
| --- | --- |
| License plate lookup | The Netherlands (RDW) |
| Listing import | AutoScout24, checked with autoscout24.nl |
| Parts shop | Autodoc in your country, otherwise the British shop |

## Install

> **Your iPhone must be up to date.** You need at least **iOS 26**; the app does not install on an older version. Check it under **Settings > General > Software Update** on your iPhone. iOS 26 works on the iPhone 11, the iPhone SE (2nd generation) and newer.

The app is not in the App Store; you build and install it yourself.

The supported way is Windows with WSL2 and a custom version of Xtool. Follow the **[complete guide](Documentation/Xtool-Build.md)** first; it covers the tools, the connection with your iPhone and signing. The custom Xtool is not available as a ready-made download yet.

With everything in place:

```bash
git clone https://github.com/JeffBSystems/bosvoro-garage.git Bosvoro-Garage
cd Bosvoro-Garage
xtool-custom dev build
xtool-custom dev run --usb
```

### Update

Make a full backup in the app and store it outside your iPhone. Then:

```bash
git pull --ff-only origin main
xtool-custom dev run --usb
```

Do not delete the app first, because that deletes your data, and keep using the same Apple ID and bundle identifier.

### Weekly manual re-signing (free Apple Developer account)

Apple's free development provisioning profile expires after **7 days**, even when there is no new app release. Bosvoro Garage must therefore be manually re-signed and pushed to the iPhone every week (preferably before expiry) with the existing custom Xtool setup. This is an Apple signing limitation, not an app bug.

Connect and unlock the iPhone, open Apple Devices on Windows, then run in WSL2:

```bash
cd ~/Development/Bosvoro-Garage
git pull --ff-only origin main
xtool-custom dev run --usb
```

Keep the existing signing identity and bundle identifier (`nl.bosvoroautomotive.garage`). Install over the existing app: its local database, vehicles, maintenance records and settings should be retained. Do not uninstall the app first. Export a full backup outside the app before updating or re-signing. If iOS refuses an in-place installation, do not delete the app without a verified backup.

**Settings > App Signing** in the app shows the real expiration date with the days and hours left. It can notify you 3 days, 24 hours and 6 hours before. The app reads the date from its own provisioning profile, so a paid account shows its own, longer period. The page also shows whether iOS has planned these notifications. iOS decides whether and when a notification appears, for example with Focus on or when the iPhone is off, so also look at the date yourself. The App Store and TestFlight add no profile; the app then says **Unknown** and plans nothing.

After installation, open the app and check that your existing data is still present. The app then finds the new date by itself and plans the notifications again. No new release or version bump is required just to renew signing.

[Apple's free account provisioning limits](https://developer.apple.com/help/account/basics/about-your-developer-account/) · [Complete Xtool guide](Documentation/Xtool-Build.md).

<details>
<summary><b>Something goes wrong</b></summary>

| Problem | What to do |
| --- | --- |
| iPhone not found | Unlock it, accept **Trust** and open Apple Devices. See the [guide](Documentation/Xtool-Build.md) |
| Login or anisette error | See [troubleshooting](Documentation/Xtool-Build.md#6-troubleshooting) |
| SDK or compiler version error | The Swift version must match the installed iPhoneOS SDK |
| The app no longer opens after about 7 days | Normal with a free Apple ID. Install it again without deleting it. **Settings > App Signing** warns you before it happens |
| The database is damaged | Start with an empty database and restore a backup. The damaged files are kept |
| The database was made by a newer version | Install that newer version again. Your data has not changed |
| No notifications | Allow them in iOS Settings, and check **Settings > Notifications** in the app |

</details>

## OBD2 adapter

The scanner is a beta and is off by default. Turn it on under **Settings > OBD2 scanner** and read the [OBD2 scanner terms](OBD2-TERMS.md) first.

You only need an adapter for reading a car over Bluetooth. Choose an ELM327 type with **Bluetooth Low Energy (BLE)**; Bluetooth Classic, Wi-Fi and USB do not work.

The app is being developed for the **Vgate iCar Pro BLE 4.0** ([Amazon.nl](https://www.amazon.nl/dp/B071D8SYXN)). Connecting and live data worked with a real one and one car; the rest still has to be tested ([first result](Documentation/OBD2-Bluetooth.md#first-result-with-a-real-adapter)). Others may work too. You can try every screen with the simulated adapter in the app, which drives an invented car.

Setup, safety and limits: [OBD2 with Bluetooth](Documentation/OBD2-Bluetooth.md).

## Your data and privacy

- **No account, server, ads or analytics.** The adapter talks directly to your iPhone
- **Internet only for something you do:** opening an AutoScout24 link, looking up a Dutch plate at the RDW (only the plate is sent), looking up an exchange rate when you change your currency (your amounts and currencies are not sent) opening Autodoc, GitHub or the website, and navigation after you turn it on (Apple Maps then receives what you look at and search for, your location and your destination, and a server with OpenStreetMap data your rounded location for speed limits that are not in the app; most limits of the Netherlands are). Autodoc has its own privacy policy and cookies
- **Backups:** one ZIP with everything, including photos, under **Settings > Backup, restore, import and export**. Before a restore, the app checks the file and makes a safety backup
- **Not encrypted:** backups and PDFs can be read by anyone who has the file. On the iPhone, the data relies on the file protection of iOS
- **App lock:** optional, with Face ID. Your data also stays covered in the app switcher

Read the full [privacy policy](PRIVACY.md), and more about [backup and restore](Documentation/Backup-Restore.md).

## Terms and liability

By using the app you accept the [terms of use](TERMS.md). The app shows them when you open it for the first time, and you can only continue after accepting them. The most important ones:

- **Reading a car with OBD2:** The OBD2 scanner has its own terms, which you accept before you can use it. They come on top of these terms, during the beta and after it. In short: using an adapter is your own choice and at your own risk, an adapter or a command can disturb or damage the electronics of a car, clearing fault codes repairs nothing, and you never operate the app while driving.
- **Navigation and driving:** Navigation has its own terms, which you accept before you can use it. They come on top of these terms. The app only uses your location after you turn on navigation, and stops when you turn it off. Navigation is only an aid. You drive the car, and you alone are responsible for how, where and how fast you drive and for following the law. Traffic rules, road signs, instructions of the police and what you see on the road always come before the app. A route, travel time, distance, your speed, a speed limit and a spoken message can be wrong, old, late or missing. No warning does not mean that you drive at a legal speed; read your speed from the dashboard. Choose your destination before you leave, never operate the app while driving, and follow the rules for phones in the country where you are. The highest speed and other records are only information, never a reason to drive fast. The routes do not take the size or weight of your vehicle or a trailer into account. You pay your own fines, and you answer yourself for breaking the rules and for an accident or damage that you cause. Directions can be wrong or no longer allowed, for example at road works: follow the road, not the app. YOUR USE OF THIS REAL TIME ROUTE GUIDANCE APPLICATION IS AT YOUR SOLE RISK. LOCATION DATA MAY NOT BE ACCURATE.
- **No warranty:** The app comes as it is, without any warranty, as far as the law allows. Nobody promises that it works without errors, suits your car or stays available.
- **Liability:** You use the app at your own risk. As far as the law allows, JeffB Systems, Bosvoro Automotive and everyone who contributed to the app are not liable for damage from using the app or from not being able to use it. That includes damage to a car, adapter, iPhone or other property, lost data, repair costs, fines, a failed inspection, a wrong purchase and a wrong exchange rate. It also includes, as far as the law allows, an accident, a fine, penalty points, a driving ban, a wrong or missing route, speed, speed limit or spoken message, and every other result of how you drive.
- **Your legal rights:** Nothing in these terms excludes or limits liability where the law does not allow that, such as for intent, deliberate recklessness or gross negligence, or for death or injury. You keep all your legal rights as a consumer.

### OBD2 scanner terms

The scanner has its own [OBD2 scanner terms](OBD2-TERMS.md), with the warnings and how to use it safely. It only works after you turn it on and confirm each of these points:

1. I have read the OBD2 scanner terms and accept them. I know that a scanner with the word Beta has not been proven yet.
2. I never operate the app while driving. While the car moves, only a passenger uses it.
3. I use it only on a car that is mine, or with permission of the owner.
4. I know that an adapter or the scanner can cause warnings, drain the battery, or disturb or damage the electronics of the car.
5. I know that clearing fault codes repairs nothing, erases information and can affect an official inspection.
6. I do not decide on safety or repairs with this scanner alone, and ask a professional when in doubt.
7. I use the scanner at my own risk. As far as the law allows, JeffB Systems, Bosvoro Automotive and everyone who contributed are not liable for damage to my car, adapter or iPhone, or for other damage or costs.

The same terms apply during the beta and after it.

### Navigation terms

Navigation has its own [navigation terms](NAVIGATION-TERMS.md) too. It only works after you confirm each of these points, and you need the internet to turn it on:

1. I have read the navigation terms and accept them.
2. I choose my destination before I leave and never operate the app while driving. While the car moves, only a passenger uses it.
3. Traffic rules, road signs and what I see on the road always come before the app.
4. I know that a route, turn, speed, speed limit or spoken message can be wrong, old, late or missing. I read my speed from the dashboard.
5. I know that Apple receives what I look at and search for, my location and my destination, and that a server with OpenStreetMap data receives my rounded location for speed limits.
6. I know that drives are recorded by themselves, also while another app is open or my iPhone is locked, and that I can turn that off.
7. I am responsible for how I drive. I pay my own fines, and I answer myself for an accident or damage that I cause.
8. I use navigation at my own risk. As far as the law allows, JeffB Systems, Bosvoro Automotive and everyone who contributed are not liable for an accident, a fine, or other damage or costs.

## Good to know

- An inspection in the app is a personal check. It does not replace an official inspection or a professional diagnosis
- The purchase inspection is written for cars with a combustion engine; for an electric car, many checks do not apply
- One iPhone and no sync. iPad support, older iOS versions and an Android app for phones and tablets are planned on the [roadmap](https://trello.com/b/V2vGjYwX/bosvoro-garage-public-roadmap), without a date; for now the app is for iPhone with iOS 26
- Reminders come on a date, around 9:00. Limits in kilometers are only shown in the app, based on the mileage you enter
- The RDW gives the date of first registration, not the year of production, and no mileage or VIN
- The AutoScout24 import and Autodoc depend on websites that can change. The app never looks up an Autodoc number by itself; you open the product
- Reading parts from an invoice is a first version. Check every line before you add it
- Exchange rates come from the European Central Bank or, for other currencies, from the open project [currency-api](https://github.com/fawazahmed0/exchange-api). They are only used to convert your amounts when you change your currency. One rate is used for everything, also for older costs
- Fuel consumption needs two complete refills with a mileage

## Documentation

| For users | For developers |
| --- | --- |
| [Install on Windows](Documentation/Xtool-Build.md) | [Architecture](Documentation/Architecture.md) |
| [OBD2 with Bluetooth](Documentation/OBD2-Bluetooth.md) | [Database](Documentation/Database.md) |
| [Backup and restore](Documentation/Backup-Restore.md) | [Testing](Documentation/Testing.md) and the [iPhone test of V1.5.30](Documentation/Device-Test-V1.5.30.md) |
| [Terms of use](TERMS.md), [OBD2 scanner terms](OBD2-TERMS.md), [navigation terms](NAVIGATION-TERMS.md) and [privacy policy](PRIVACY.md) | |
| [Changelog](CHANGELOG.md) | [Error handling](Documentation/Error-Handling.md) |
| [Roadmap](https://trello.com/b/V2vGjYwX/bosvoro-garage-public-roadmap) and [notes](Documentation/Roadmap.md) | [Inspection template](Documentation/Inspection-Template.md) |
| | [Audits](Documentation/Audits/README.md) and [brand](Documentation/Branding.md), [releases and how to check them](Documentation/Releases.md) |

## Releases

All 40 [releases](https://github.com/JeffBSystems/bosvoro-garage/releases) from V1.0 up to and including V1.5.20 are published, each with a signed tag that GitHub shows as **Verified**. V1.5.20 is the latest. V1.5.5 was skipped on purpose. New releases are published one at a time, after their signed tag is pushed and verified. A release holds the source code only; [Releases](Documentation/Releases.md) explains how to check one.

## Contribute

- **Found a bug?** Check the [open issues](https://github.com/JeffBSystems/bosvoro-garage/issues) first, then open a new one with the version, the steps, what you expected and what happened. Leave out license plates, VINs and other personal data
- **Curious what is coming?** Planned and finished features, and a short overview of open and patched bugs, are on the [public roadmap](https://trello.com/b/V2vGjYwX/bosvoro-garage-public-roadmap). The details of a bug are in its GitHub issue. Have an idea? Open an issue for that too

Pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) has the short version. Read [AGENTS.md](AGENTS.md) first, add a test and leave the attribution as it is. New source files start with the same notice as the others, and your contribution falls under the same license and additional terms. Run the tests on Linux or WSL2 with `Scripts/test.sh --parallel`.

## Made with help of AI

AI tools were used while making this app, for writing, checking and testing code and texts. JeffB Systems decides what goes into the app. The app itself contains no AI service and sends nothing to one.

## Bosvoro Automotive

Bosvoro Garage is the first product of [Bosvoro Automotive](http://bosvoroautomotive.nl/). In development or planned: **Connect** for connected vehicles, **Garage Pro** with extra modules, a **web panel** and the **website**. Whatever comes, Bosvoro Garage keeps working on its own and offline.

## License and copyright

Copyright © 2026 **JeffB Systems**, the maker and owner of Bosvoro Garage. Bosvoro Automotive is the brand of the product.

- **Code and documentation:** [GNU General Public License, version 3](LICENSE), with [additional terms](NOTICE.md#additional-terms). You may use, change and share the app. The credit to JeffB Systems and Bosvoro Automotive always stays visible in the app, also if you release it again under another name. Mark your changes, and share the source code of your version under the same license
- **Names, logos and app icon** of Bosvoro Garage and Bosvoro Automotive: **not** part of that license. Your own version needs its own name, logo and icon. See [NOTICE.md](NOTICE.md)
- **Example photos** and other parts of third parties: their own licenses, see [third-party notices](THIRD-PARTY-NOTICES.md)

<p align="center"><a href="https://github.com/JeffBSystems"><picture><source media="(prefers-color-scheme: dark)" srcset="Branding/png/jeffb-systems-logo-on-dark.png"><img src="Branding/png/jeffb-systems-logo-on-light.png" alt="JeffB Systems" width="220"></picture></a></p>

<p align="center"><b><a href="https://github.com/JeffBSystems">Made by JeffB Systems</a></b><br><a href="http://bosvoroautomotive.nl/">A Bosvoro Automotive product</a></p>
