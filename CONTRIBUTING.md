# Contributing to Bosvoro Garage

Thank you for helping. You do not have to be a programmer.

## Without code

- **Report a bug:** open an [issue](https://github.com/JeffreyBoszhard/bosvoro-garage/issues/new/choose) with your app version, iPhone, iOS version and the steps to see it
- **Improve a translation:** the texts are in [`Resources/Languages`](Sources/BosvoroGarage/Resources/Languages) as one JSON file for each language. Dutch, German, French, Polish, Russian and Arabic still have to be checked by native speakers. Change only the text on the right, and leave marks such as `%@` in place
- **Try an OBD2 adapter:** reading a car is in **beta**. Say which adapter and which car you used, and what worked. Only test while parked, and read the [scanner terms](OBD2-TERMS.md) first
- **Ask or suggest something:** use the [discussions](https://github.com/JeffreyBoszhard/bosvoro-garage/discussions). The [roadmap](https://trello.com/b/V2vGjYwX/bosvoro-garage-public-roadmap) shows what is planned

Everything here is public. Never share a license plate, VIN, address, backup, password or other personal data, also not in a screenshot or log.

## With code

1. For something large, open an issue or discussion first
2. Read [AGENTS.md](AGENTS.md) and [Architecture](Documentation/Architecture.md)
3. Make your change with a test. A bug fix starts with a test that fails without the fix
4. Run the tests on Linux or WSL2 with Swift 6.2 and `libsqlite3-dev`: `Scripts/test.sh --parallel`
5. Open a pull request, and say what you tested and what you did not. Say it if something was only simulated

Building the app itself needs a custom version of Xtool that cannot be downloaded yet; see the [guide](Documentation/Xtool-Build.md). The tests do not need it.

OBD2 in this app only reads, and clears fault codes after confirmation. Changes that program, code or control a car are not accepted.

## License

You keep the copyright on your work and share it under the GPL-3.0 with the additional terms in [NOTICE.md](NOTICE.md). Leave the notices, credits and logos as they are, and start new source files with the same notice.

Made by [Jeffrey Boszhard](https://github.com/JeffreyBoszhard). A [Bosvoro Automotive](http://bosvoroautomotive.nl/) product.
