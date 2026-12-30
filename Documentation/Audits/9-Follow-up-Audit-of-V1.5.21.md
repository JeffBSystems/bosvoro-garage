# Audit 9: follow-up audit of V1.5.21

Done on December 30, 2026, on commit `841b3aa`, before V1.5.21 was released. Everything ran on Linux with simulated files, GPS, map data and connections. **Nothing here was tried on an iPhone, on the road, or with an adapter or car.**

## Findings

| Issue | Priority | Cause | Fix | Repeated on the old code |
| --- | --- | --- | --- | --- |
| [#133](https://github.com/JeffBSystems/bosvoro-garage/issues/133) A damaged list of changes brought deleted places, drives and OBD2 reports back | P0 | A list that could be opened but not understood was skipped, and the original file was then shown and written over | The older data stays hidden and both files stay as they are, with a clear message. If the list can be read again, everything is put together correctly | `testADamagedJournalDoesNotBringPlacesAndDrivesBack` and `testADamagedJournalDoesNotBringReportsBack`, each with four kinds of damage |
| [#132](https://github.com/JeffBSystems/bosvoro-garage/issues/132) Navigation could be turned on without a confirmed connection | P1 | The page started with "online", and every answer of iOS except "no connection" counted as online | Only a connection that iOS reports counts. Unknown, waiting, and an answer from before the page closed do not | The old monitor said "online" for a connection that still had to be made. New: `testOnlyAConfirmedConnectionCounts` |
| [#134](https://github.com/JeffBSystems/bosvoro-garage/issues/134) A speed limit on a road that is not there | P1 | Missing points were left out, so the points around them became one straight road | The road ends at the gap. The gap itself counts as a road without a known limit, so a road next to it gives no limit there either | `testAGapInARoadIsNotARoad` |
| [#126](https://github.com/JeffBSystems/bosvoro-garage/issues/126) No new question after turning speed limits on again | P1 | The pause of 20 seconds, or up to 15 minutes after errors, went on | Turning speed limits or navigation off ends that pause. In normal use it is unchanged | `testTurningLimitsOnAgainAsksRightAway` |

## Showing the older data

Without a way out, damaged changes would hide the older data for good. That is why the message has a button **Show the older data**. It asks first, because deleted things can be in it again. The damaged file then gets another name and stays until **Erase all data**, which also removes damaged lists. A list that was already used, but could not be cleaned up, does not hold anything back.

## Tests that were changed

Two older tests expected the mistakes themselves. They are stricter now:

- `testABrokenPendingFileAndARepeatedMerge` expected the deleted drive to come back. It now expects that it stays away, with a message, and that the original file is not touched
- `testTheServerGetsARoundedPlace` expected a limit in the middle of a gap. It now expects the limit on the part that exists, and none in the gap

## Also checked

| Part | Result |
| --- | --- |
| Everything changed since audit 8: guidance, navigation terms and the internet check | Tasks, late answers, ignored errors and stopping were read again. Nothing else found |
| Reports of the hardware test while the history cannot be read | They are only in memory and never removed from a file |
| Unnecessary code | One text that is no longer used was removed |

## Known limits

- iOS can report a connection for Wi-Fi without internet or with a login page. The app does not check a server for this, because that would send something before the terms are accepted
- Close to the end of a gap, within about ten meters, no limit is shown either

## Not verified

The checks for an iPhone, adapter and car are in [Testing](../Testing.md), under **V1.5.21**.
