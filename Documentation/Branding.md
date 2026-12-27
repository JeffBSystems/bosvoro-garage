# Brand

| | |
| --- | --- |
| **Bosvoro Automotive** | Parent brand. Tagline: *Your vehicle. Under control.* |
| **Bosvoro Garage** | Vehicle Management & Diagnostics; this app |
| **Bosvoro Connect** | Future connected vehicle platform. Now: Boszhard Connect, a separate project that has not been changed |
| **JeffB Systems** | The maker, shown as *Made by JeffB Systems* |

Use *Bosvoro Garage* for the app. Use *Bosvoro Automotive* only for the parent brand, as in "A Bosvoro Automotive product".

## Logo

The mark is a split B with a blue bar as its stem. Each product adds one sign to the same B: Garage a garage, Automotive a rev counter, Connect a signal.

There are two styles:

- **Detailed**, with metal and light: app icon, README, About, lock screen, and the top of PDF files. On a screen not smaller than about 60 points; in a PDF it is 34 points, because paper and zooming show more detail
- **Flat**: small places without room for detail. Until V1.5.9 also in PDF files

| Files in `Branding/svg` and `Branding/png` | Use |
| --- | --- |
| `bosvoro-garage-emblem` | App icon, 1024×1024 without transparency or rounded corners. Copies are in `Resources` for Xtool and, at 512 pixels, in `Resources/Brand` of the app |
| `bosvoro-garage-logo-detailed`, `bosvoro-garage-logo`, `bosvoro-garage-compact`, `bosvoro-garage-icon` | The app |
| `bosvoro-garage-banner`, `bosvoro-garage-social-preview` (PNG only) | Top of the README, and the social preview on GitHub. Real screens of the app, with live data from the simulated adapter; only the status bar and the name of the maker were drawn again |
| `bosvoro-automotive-emblem`, `-logo-detailed`, `-logo`, `-icon` | Parent brand |
| `jeffb-systems-emblem`, `-logo`, `-icon` | The maker: a J that ends in a connection point, with the curves of a B. The emblem is the profile picture on GitHub, and the logo is at the bottom of the README. Not used in the app, which shows the name as text |
| `bosvoro-connect-concept-emblem`, `-logo-detailed`, `-logo`, `-icon` | Concepts for later, not used anywhere |

Every logo and icon has a version `-on-light` and `-on-dark` with a transparent background. The SVG files are the source and need no font. The app draws the flat mark and the wordmark from the same shapes in `Domain/Brand.swift`; after changing an SVG, change that file too. A test compares the mark.

## Colors

| Color | Light background | Dark background |
| --- | --- | --- |
| Anthracite / white | `#1B2028` | `#FFFFFF` |
| Electric blue | `#0A66FF` | `#3B8CFF` |
| Secondary text in logos | `#5B6472` | `#A9B3C1` |

In the app, blue is the accent color. Backgrounds, bars and Liquid Glass stay those of iOS. Red, orange and green keep their meaning for results and warnings and are never used for the brand.

## In the app

| Part | Where |
| --- | --- |
| `BrandLogo` | Lock screen, empty dashboard |
| `BrandHeader` (logo, description, credit, parent brand) | Settings > About |
| `BrandFooter` (credit and parent brand as the last lines of a list) | Overviews, detail screens and settings |
| `BrandCredit` | Lock screen (text only), start-up error, empty dashboard |
| `PDFBranding` | PDF files: the emblem of the app with the wordmark BOSVORO GARAGE at the top and *Bosvoro Garage* at the bottom, nothing else. No maker, no parent brand and no author in the file properties |

Tapping "Made by JeffB Systems" opens the GitHub profile, and "A Bosvoro Automotive product" opens `http://bosvoroautomotive.nl/`. In a version with another name or logo, "Modified version of Bosvoro Garage" is shown above them.

The names, credits and addresses are stored in `Domain/Attribution.swift` and once more in `CGarageSupport/attribution.c`, each checked with a fingerprint. If neither can be read, the app uses a readable copy and shows "Unverified version of Bosvoro Garage" above the credits; it never stops. What others may do with them is in [NOTICE.md](../NOTICE.md).

`Scripts/brand.sha256` lists the logos, the app icon and the license with their checksums. `Scripts/check-brand.sh` compares them on GitHub and before the tests, not during a build. After a new logo or icon, run `Scripts/check-brand.sh --update` and put the checksum of `emblem.png` in `Domain/Attribution.swift`.

The credit is left out of PDF files, editors, pickers, report options, a section of a running inspection and live data, where it would be in the way.

## Identifiers

These decide where the data of the app is. Do not change them again.

| Name | Value |
| --- | --- |
| Bundle ID | `nl.bosvoroautomotive.garage` |
| Data folder | `Application Support/BosvoroGarage` |
| Product, target and source folder | `BosvoroGarage` |

## What keeps an earlier name

| Name | Why |
| --- | --- |
| `s24.boszhard-connect-integration` in the inspection template | Links inspections in existing backups to their question; never shown |
| The names in `Brand.formerNames` | SQL exports made under an earlier name of the app can still be imported |
| Test backups in `Tests/GarageCoreTests/Fixtures` | Made by the real old versions, to prove that restoring them works |

Error codes start with `BG-`, which also fits the new name. The app stores nothing in the Keychain.
