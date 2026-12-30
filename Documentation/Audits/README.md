# Audits

Checks of the source code, in order: 1 to 6 before V1.0, and 7 to 10 for V1.5.21, which later became V1.5.30. Everything found since V1.0 is in [GitHub Issues](https://github.com/JeffBSystems/bosvoro-garage/issues). Every finding has its cause, fix and test. They were done on Linux with a simulated car, not on an iPhone, adapter or car.

| Audit | About |
| --- | --- |
| [1. Stability](1-Stability.md) | Data, errors and calculations: 63 findings in three rounds |
| [2. OBD2](2-OBD2.md) | Bluetooth, fault codes and clearing: 45 findings |
| [3. Parts and clearing](3-Parts-and-Clearing.md) | Scanning parts, invoices, other calendars and digits |
| [4. Modules, invoices and texts](4-Modules-Invoices-and-Texts.md) | Modules that answer late, Autodoc, currencies and translations |
| [5. Currencies and numbers](5-Currencies-and-Numbers.md) | Clearing per module, invoices with several currencies, one way to read numbers |
| [6. Costs, archive and units](6-Costs-Archive-and-Units.md) | Recurring costs, archived vehicles, reminders and units |
| [7. Navigation and microphone](7-Navigation-and-Microphone.md) | Drives, places, speed limits, the microphone and erasing in V1.5.21: 8 findings |
| [8. Second audit of V1.5.21](8-Second-Audit-of-V1.5.21.md) | App Signing, gaps in the GPS, deletions after a restart, the test report: 12 findings |
| [9. Follow-up audit of V1.5.21](9-Follow-up-Audit-of-V1.5.21.md) | Damaged pending changes, turning on navigation, missing pieces of a road, speed limits: 4 findings |
| [10. Deep audit of V1.5.21](10-Deep-Audit-of-V1.5.21.md) | Erasing the OBD2 history, starting a drive, GPS that stops, the app lock, speed of the live data log and unused code: 9 findings |
