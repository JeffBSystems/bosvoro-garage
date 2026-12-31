# OBD2 with Bluetooth (Beta)

The app talks directly to an ELM327-type adapter with Bluetooth LE. No account, server or internet is involved.

> **Status:** first connection with a real adapter and car on December 29, 2026, with V1.5.15: see [the first result](#first-result-with-a-real-adapter). Reading fault codes, the hardware test and longer use have not been done yet, so OBD2 stays beta.

## Which adapter

| Adapter | Works? |
| --- | --- |
| Bluetooth LE (4.0 or later), ELM327 type, such as the Vgate iCar Pro Bluetooth 4.0 | Connects and gives live data with one iPhone and one car; the rest is not yet proven |
| Classic Bluetooth (2.0 / 3.0) | No, iOS does not allow it for these adapters |
| USB, such as ELM327 V1.5 with CH340 | No, an iPhone app cannot use USB serial devices |
| Wi-Fi | Not built |

The Vgate iCar Pro is expected to appear as `IOS-Vlink`, with service `18F0`, notify `2AF0` and write `2AF1`. This comes from public reports by other users and has not been checked here.

## How to use it

The scanner is off by default. First open **Settings > OBD2 scanner (Beta)**, read the [OBD2 scanner terms](../OBD2-TERMS.md), confirm each point and turn it on. While it is off, `OBDController.connect` refuses every connection, also with the simulated adapter. This choice belongs to the iPhone and is not in a backup.

1. Plug in the adapter and switch the ignition on. Do not pair it in the iPhone settings; close other apps that use it.
2. Open **Workshop > OBD2 scanner (Beta)**, which needs no vehicle, or a vehicle and then **Read car with OBD2 adapter (Beta)**. Search. While Bluetooth is off, restarting or not allowed, the search button is grey and the reason is next to it. This follows Bluetooth itself and not airplane mode, because Bluetooth can be on then. Opening the screen never asks for permission; the first search does. If Bluetooth is not ready within ten seconds, the search ends with a message; the time that iOS asks for permission does not count. A restart of Bluetooth empties the list
3. Choose the adapter, then **Read the car**.
4. Check the car. If the vehicle identification number differs from the stored one, saving and clearing are blocked until you open the right vehicle or correct the number. If the car gives no number, you confirm it yourself.
5. Save the result with the car. Only then, and only with [safe mode](#safe-mode) off, can fault codes be cleared, with the engine off and the ignition on.
6. Just before clearing, the app reads the stored and pending codes once more. If they are not exactly the saved ones, nothing is cleared: the new scan is shown, and has to be saved and confirmed again. You can stop until the command itself is sent.

## Safe mode

On by default since V1.5.14: the scanner only reads, also with the simulated adapter. `OBDController.clearCodes` refuses before anything else happens, with `BG-OBD-021`, so this does not depend on the button.

Turn it off in **Settings > OBD2 scanner**. The app asks twice. If the app lock is on, iOS also asks for Face ID, Touch ID or the passcode; any other outcome than a clear yes leaves safe mode on. It stays off until you turn it on, turn off the scanner or erase all data. It cannot be changed while fault codes are being cleared. The choice belongs to the iPhone and is not in a backup.

## Transmission

Since V1.5.15 the app knows two standard values of service 01. Both only read, and both depend on the car.

| Value | Shown as | Decoding |
| --- | --- | --- |
| `65` | Transmission position: **P / N** or **D / R** | Two bytes. Bit 1 of the first says that the position is included; bit 1 of the second is 0 in park or neutral, and 1 in a forward or reverse gear |
| `A4` | Current gear | Four bytes. Bit 0 of the first says that the gear is included; the upper four bits of the second are the gear |

- P and N cannot be told apart, and D and R neither. Never use this to decide whether a car is safely parked
- A gear of 0 means that the car reports no gear. That can also be when it stands still in D. Which number a car gives in reverse is not known, so the app shows the number as it is
- `65` also holds other values, such as a recommended gear. A car can list `65` without the position. Therefore the app asks both once when it connects, and treats the value as not supported by a module that says it is not included
- The raw answers are in the test report as **Raw answer of …**, including the gear ratio in the last two bytes of `A4`
- The decoding comes from public descriptions of SAE J1979 and measurements by others, not from the official standard. It has not been checked with a real car by this project

### What is not there

- The two values above are all that public, checked sources describe for the transmission. The requested gear, temperature of the transmission oil, speeds of the input and output shaft, slip of the clutch or torque converter and most fault codes of the transmission are commands of the maker. The app does not send those, and does not estimate a gear from speed and engine speed
- Without `65` and `A4` the live data page and the test report say that the car gives no gear or selector position. A car with a manual gearbox normally does not give them either
- **The address of a module does not say what it is.** `7E9` is often called the transmission, but that is a habit and not a rule. Only the name that a module gives itself (service 09, `0A`) counts. Without a name the report says that its task is not known

## Values, groups and calculations

The [fault code library](V1.6.md#6-fault-code-library) explains general codes. It sends nothing to the car and also works without the scanner.

Since V1.5.30 the app knows more values of service 01. The formulas come from public tables of SAE J1979 and open-source code, not from the official standard, and none has been checked with a real car yet.

| Group | New values |
| --- | --- |
| Engine | `43` absolute load, `45` relative throttle, `47` throttle B, `4C` commanded throttle, `4A` second pedal sensor, `5A` relative pedal, `61` requested torque, `62` actual torque, `63` reference torque |
| Fuel | `22` and `59` rail pressure, `24`, `25`, `34` and `35` measured lambda, `52` ethanol, `5D` injection timing |
| Hybrid | `5B` hybrid battery remaining |
| Emissions | `2D` EGR error, `2E` purge, `32` evaporative pressure, `3D` and `3E` catalyst temperatures, `4D` and `4E` time with the warning lamp and since clearing |

- **Not decoded.** For `64`, `66` to `79`, `84`, `8E`, `9A`, `9D`, `A2` and a few others no reliable description of the layout was found. *Available values* asks them once if the car lists them, and only puts the raw bytes in the test report. The app never shows them as a value
- **Not supported is not zero.** A value that the car does not list cannot be chosen, and a value without an answer shows *No value* or *Not live*, never 0
- **Calculated** (`OBDCalculated`): boost = intake pressure − barometric pressure; torque = actual torque in percent × reference torque; power = torque × engine speed; consumption = fuel rate ÷ speed, from 5 km/h. They need live values that are not doubtful, and stand under *Calculated, not measured by the car*
- **Average consumption** (`OBDTripFuel`) counts fuel and distance only while the car gives both. A gap is never filled in. It shows after 500 m
- **No remaining range:** the app does not know the size of the tank, so any number would be a guess
- **Graphs** (`OBDTrack`) hold at most 240 points per value, whatever the length of the session, and are not kept afterwards
- **The car's own tests** (`OBDMonitorTests`, service 06): the app asks for the list and then once for each part, only on CAN. It compares the value with the limits that the car sends along. A result of all zeros means that the test has not run yet. A scale that the app does not know is shown without a unit

## What it does and does not do

- Reads the emission-related data of standard OBD2 (SAE J1979): services 01, 02, 03, 06, 07, 09 and 0A. Clears with service 04
- ABS, airbag and comfort systems use commands of the manufacturer and are not read
- `OBDCommand.isAllowed` is the only gate to the adapter: the Bluetooth code only accepts an `OBDRequest`, which cannot be made for anything else. Programming, coding and actuator tests are impossible
- Only freeze frame 0 is read, of every module that has one. A module with a fault code that does not answer is named as "no answer" and the scan is incomplete; only an empty freeze frame or a refusal counts as "has none"
- Every value of a freeze frame is expected from each module that lists it (`02 00`). No answer, a refusal and damaged data each make the freeze frame partial, with the module and the value; only "not supported" counts as an answer
- Clearing needs a complete answer about stored (03) and pending (07) codes from every module. An empty list is an answer; silence, a refusal, damage or "not supported" is not. A car that does not support service 07 can therefore not be cleared with this app
- Clearing is not possible in a car that does not report RPM or speed, because the app then cannot establish that the engine is off and the car stands still
- A module that first answers after the fault codes were read is asked for them once more. If it stays silent, the scan is incomplete and clearing is blocked, or reported as not verified
- When a list is asked twice, the second valid answer of a module replaces its first. A code that is gone then is kept as "seen once", on the screen, in the notes and in the test report. No answer, a refusal or a damaged answer never removes a code
- Saving also keeps the original scan, apart from the session you can edit. You see it with the session, it is in both kinds of backup, and it cannot be changed
- Before clearing, that original must be there and unchanged, and the saved scan must still have every code with its own module, status and freeze frame. Your own notes, description and severity do not matter
- Clearing is not possible when modules report different vehicle identification numbers, also not after confirming the vehicle. Saving the scan is possible
- Clearing also erases the freeze frame and resets the readiness monitors. Permanent codes disappear only when the car itself finds that the fault is gone
- Diesel cars before 2004, petrol cars before 2001 and electric cars may not answer at all

## How it is built

| Part | File | Tested on Linux |
| --- | --- | --- |
| Allowed commands, frames, codes, values, monitors | `Domain/OBDMessages.swift` | Yes |
| Texts of common codes | `Domain/OBDCodes.swift` | Yes |
| One question at a time, time limits, choice of channel | `Domain/OBDLink.swift` | Yes |
| Connect, read, clear | `Domain/OBDSession.swift` | Yes |
| Connection health, available values | `Domain/OBDHealth.swift`, `Domain/OBDAvailability.swift` | Yes |
| History, reports and known adapters | `Domain/OBDHistory.swift`, `Domain/OBDRecorder.swift` | Yes, not the file protection of iOS |
| Hardware test | `Domain/OBDHardwareTest.swift` | Yes, with the simulated adapter |
| State of the screen, test report | `Domain/OBDController.swift` | Yes |
| Age and rate of live values | `Domain/OBDLive.swift` | Yes |
| Simulated adapter | `Domain/OBDSimulator.swift` | Yes |
| CoreBluetooth | `Services/BluetoothAdapter.swift` | Its logic, with a stand-in for CoreBluetooth |
| Screens | `Features/Diagnostics/OBDViews.swift`, `OBDToolsViews.swift` | Only type-checked with stand-ins |

After a time-out, a stop or unexpected data, nothing is sent until the adapter answers a check correctly. If it does not, the connection is closed. Answers that do not repeat the question are refused.

## What the results mean

| Shown | Meaning |
| --- | --- |
| No fault codes found | Every module answered completely, for stored and pending codes |
| Partial scan | Something was refused, missing or damaged; the part and module are named |
| Failed scan | The stored codes could not be read; says nothing about the car |
| Not live | The last good value of this item is too old, or the car stopped giving it |
| Cleared and checked | Confirmed, and afterwards every module reported no stored or pending codes |
| Not confirmed | The command may have reached the car. Read again before doing anything else |
| Nothing was cleared | The command was certainly not sent, or every module refused it |

## How fast live data updates

ELM327 adapters answer one question at a time, so the app never sends a second question before the first is answered. Since V1.5.16 values that change fast are asked for more often than values that change slowly (`Domain/OBDPolling.swift`).

| Value | Aim, times per second |
| --- | --- |
| Engine speed, vehicle speed | 4 to 10 |
| Throttle | 3 to 5 |
| Engine load and other fast values | 2 to 3 |
| Fuel trims | 1 to 2 |
| Temperatures, battery voltage | 0.5 to 1 |
| Fuel level | 0.2 to 0.5 |

These are aims, not promises: the car and the adapter decide what is reached. If there is not enough time for everything, each value waits longer in proportion. A value that has waited for eight seconds goes before all others, so nothing is forgotten.

**Modes.** Under **Settings > OBD2 scanner > Live data speed**: *Battery Saver* asks least often (half of the lowest aim), *Balanced* is the default (the middle) and *Performance* aims for the highest. A change counts from the next **Start**.

**Several values in one question.** On a car with CAN, one question of service 01 may ask for up to six values. The app only does this for values of the same module, after each of them was read on its own, so that the length of every answer is known. An answer that is incomplete, damaged or does not fit exactly is thrown away completely. The app then asks the same values one by one. If they do come that way, combining was the problem: the app goes from six to three values, and then to single questions for the rest of the connection. Older protocols and the mileage always use single questions.

**Slowing down.** After two missed answers in a row, many missed answers, or answers that become much slower than usual, the app asks half or a quarter as often. That also counts for slow values, but no value waits longer than eight seconds. After 15 good seconds it goes back one step. In the background it asks for each value at most twice per second, and once per second with Battery Saver; there no value waits longer than five seconds, because iOS pauses an app that is quiet for too long. Only if the whole car is silent, all values are asked for one time without waiting, to see quickly that they are no longer live.

**On the screen.** The screen changes at most ten times per second, whatever arrives; reports and log files keep every measurement with its own time and value. *Smooth gauges* only moves the arc more gently between two measurements, never the number. A gauge without a live value says why: *Waiting…*, *Not live* (measured before, but too old), *No value* or *Not supported*. A value becomes "Not live" after two missed answers, or when it is older than 5 to 15 seconds.

**Measured.** Connection health, the live data report and the test report show questions and values per second, the average, median, P95 and highest answer time, answers that did not come in time, the mode, whether combining works, how often the app went back to single questions, and the longest time without a value. The hardware test step **Live data speed** measures the chosen values for 15 seconds one by one, as before V1.5.16, and then 15 seconds in the chosen mode, and puts both in the report. It only passes if both measurements were complete, in the right mode and with all chosen values.

| Seven values, 60 seconds, **simulated** with 86 ms for each answer | Questions/s | Values/s | Engine speed/s | Coolant/s |
| --- | --- | --- | --- | --- |
| One by one, as before V1.5.16 | 11.4 | 11.4 | 1.6 | 1.6 |
| Battery Saver | 2.1 | 7.0 | 2.0 | 0.3 |
| Balanced, the car does not accept combined questions | 11.4 | 11.3 | 3.7 | 0.5 |
| Balanced | 7.0 | 22.8 | 6.9 | 1.0 |
| Performance | 10.0 | 30.8 | 9.9 | 1.4 |

**V1.5.30 next to the code before the new values, simulated.** Same machine, 88 ms per answer, *Performance*, 20 seconds each:

| | Before | V1.5.30 |
| --- | --- | --- |
| Two values: questions, values and engine speed per second | 9.9 / 20.1 / 9.9 | 10.0 / 20.1 / 9.9 |
| Eight values: questions, values and engine speed per second | 10.0 / 34.1 / 9.7 | 10.0 / 34.1 / 9.7 |
| Time without an answer, fallbacks | 0 / 0 | 0 / 0 |

**Long sessions, simulated.** `SoakTests` asks as many questions as 30, 60 and 120 minutes with the real adapter (9.4 per second), without waiting. After 67,856 questions and 407,282 measurements there was no lost connection, timeout or value outside what the simulated car gives. Memory went from 53.9 MB at 30 minutes to 55.5 MB at 120 minutes. This says something about the app, not about Bluetooth, iOS or a car.

The 86 ms is the average of the first real car, but the rest is simulated on Linux: every answer takes the same time there, also a combined one. A real adapter can need longer for a combined answer, and a real car can refuse it. What a real car reached is under [Second test](#second-test-v1516).

## On the Lock Screen and in CarPlay

Under **Live data > Lock Screen and CarPlay** you choose up to four values. After **Start** they are shown as a Live Activity on the Lock Screen and in the Dynamic Island. iOS 26 also shows Live Activities on the CarPlay Dashboard. This is not a CarPlay app, which needs permission from Apple, and there is nothing to operate.

- **Only to look at.** There are no buttons, and nothing extra is sent to the car
- **Background.** On by default since V1.4. Only while the Live Activity is visible does live data go on when the iPhone is locked or another app is open. Remove it, or swipe the app away, and it stops, also while reconnecting: the app checks that the Live Activity is still there before every question to the car. Reading and clearing never go on in the background
- **Lost connection.** The app tries the same adapter again for five minutes and goes on with the same values. After five minutes it stops, also in the middle of an attempt. Only live values are asked for again. The live data log starts a new file
- **The same car?** Before live data starts and after a lost connection the app reads the vehicle identification number (service 09). Another number: live data stops. No number: it goes on, but the lowest and highest values start again. The number stays in memory and is not logged. The hardware test step **Disconnect and connect again** reads the number just before and just after, and only passes if both are exactly the same. Until then the new connection counts as another car, also if the check is stopped
- **How often.** At most once per second, because iOS limits apps that update too often
- **No old numbers.** A value that is no longer live becomes "–". If iOS stops the app, the Live Activity says "Not live" after about 12 seconds
- **It still stops** after eight hours, when the engine has been off for ten minutes, and after one hour without a single measured engine speed, also if the car says it supports it, or with the engine off and the speed unknown. A new connection does not start these limits again. Asking for values keeps the control units awake and could drain the car battery
- **Privacy.** Anyone who sees the screen can read the values. It never shows a licence plate, vehicle identification number or the name of the car

**Not yet proven:** in a real car this was only tried for about three seconds in another app. Whether iOS keeps the connection going for a whole drive with the screen off, and how it looks in CarPlay, has to be checked on an iPhone and in a car.

### Sparing the car battery

Live data stops after eight hours, after ten minutes with the engine off, and after one hour in which the app could not tell whether the car was in use. For that the app reads engine speed and speed every five seconds, also if you did not choose them; it does not show or log them then. An unknown speed is not the same as standing still: a hybrid can drive with the engine off. Looking for a lost adapter counts for the eight hours and the hour.

### What keeps it going in the background

iOS wakes the app for every answer over Bluetooth and then gives it about ten seconds. So the app never waits longer than a few seconds without asking something, asks for extra time every five seconds, and leaves one Bluetooth attempt open after a lost connection: that attempt wakes the app when the adapter is back. If the adapter answers but the car does not, the app keeps trying for five minutes. In the background it asks for each value at most twice per second. iOS decides how long an app may go on: it can refuse extra time or pause the app at any moment. The test report then says how often and how long, and lists what happened during live data.

## Checking the connection and the car

These are on the adapter screen, under **Check** and **Looking back**.

| Part | What it does | What it sends |
| --- | --- | --- |
| Connection health | Answer time, questions without an answer, checks of the adapter, lost connections, connected time and signal strength | Nothing to the car. The signal comes from iOS, once per six seconds while the screen is open |
| Available values | One question for each value that a module says it supports. Works, no value, refused, no answer in time and unreadable are kept apart | Service 01, once for each value, at most 90 seconds |
| Hardware test | Fourteen steps, see below | Only what reading and live data already send |
| Live data reports | Made from what live data measured anyway | Nothing |
| Connection history, known adapters | How each connection ended, and which adapters worked before | Nothing |

- **Connection health** is an estimate. It needs ten answers first. *Unstable* means that at least 10% of the last 50 questions had no usable answer, or that the connection was lost in the last five minutes; *slow* means 400 ms or more on average. These limits were chosen without a real adapter and may have to change
- **Hardware test.** The code behind it gets the car through `OBDTestCar`, a list of what it may do. Clearing and free commands are not on that list, and `canClear` is off while a test runs. Clearing stays a separate choice of the user, outside the test
- **What a test proves.** Each time the user connects, a new test starts, because the same adapter can be in another car. Only the step that connects again, and an automatic new connection with the same vehicle identification number, stay in the same test. If the app cannot confirm the car, the step says so and does not pass. The report of the connection is kept with each test in memory, so a report that is shared later never has another connection in it; after a restart of the app only the results are left. *Passed* in the background needs real values: on average one every two seconds, no gap of more than ten seconds, no pause and no lost connection
- **Not everything read.** The app first asks the car for lists of what it supports. If a list does not come, the values in it and after it are *not known*, not *not supported*, and the step *Available values* does not pass. Permanent codes (service 0A) are judged too, except when the car says it does not have them. This does not change the rules for clearing
- A step is *passed* only for what was measured, or for what you confirmed; the report says which. Stopping, leaving the app or a missing condition gives *not tested*, not *failed*. A run with the simulated adapter says so on every line and can never become a real one
- **Known adapters.** iOS gives each Bluetooth device its own number on your iPhone. The app keeps it to recognize the adapter, and never shows or shares it. The app does not connect by itself, and an unknown device still needs your confirmation
- **Of which vehicle.** Each report, connection and test keeps the vehicle it belongs to. If the car gave its identification number, the vehicle in the app with that number gets it, also if another one was chosen. If no vehicle or more than one has that number while the chosen vehicle has another, it is kept without a vehicle. Without a number the choice of the user counts. The page of a vehicle only shows, counts, shares and deletes what is from that vehicle; Workshop shows everything with the name. A log belongs to the vehicle of its report; if that is not certain it is only in Workshop. Records from before V1.5.30 are never moved to another vehicle
- **Where it is kept.** One file, `OBD2/history.json`, outside the database and outside backups, with file protection of iOS: 200 connections, 30 live data reports, 10 adapters and 10 tests. A running measurement is written every 30 seconds, so a report is left when iOS stops the app. A file that cannot be read is never overwritten. What the user deletes in the meantime is left out as soon as the file can be read; that is only remembered while the app is open, and the app says so. **Erase all data** removes it

## What is logged

| What | Where | Contains |
| --- | --- | --- |
| Warning at impossible values | Live data, Read the car and the reports | Fuel trims, timing and throttle position that cannot be right while the engine runs. Not on the Lock Screen, in CarPlay or in the widgets. The number is never changed |
| Live data log | Adapter screen > Live data logs | CSV with each value, clock time, module, response time, missed values and the reason it stopped. The last ten are kept; two in the same second each get their own file. Written in the background, so slow storage does not hold up measuring |
| Test report | Adapter screen > Share test report | Bluetooth services found, kind of writes, protocol, modules, supported values, response times, last commands with raw answers |
| Reports of tests, live data, available values and connections | Adapter screen, only when you share them | Codes, counts, times and measured values, without mileage |
| Error log | Settings | Errors with their code |

None of these has a licence plate, vehicle identification number or mileage, and nothing is sent by itself. The live data log does show when and how fast the car drove.

## First test with the real adapter

Parked:

1. Build and install at home first, and check that the app opens. Try the simulated adapter once
2. Close other OBD2 apps. Plug in the adapter, start the engine and only then connect: starting the engine can restart the adapter
3. Connect in **Workshop > OBD2 scanner (Beta)**. Share the test report right away, also if connecting fails
4. Open **Hardware test** and tap **Run these checks**. It takes a few minutes and only reads. Share the test report, also if steps failed
5. Do the four steps of **Together with you**, one at a time. Leave *Stops when the engine is off* for last: it takes ten minutes and uses a little of the car battery
6. Look at **Connection health** during live data, and note the updates per second with only RPM and with the standard values
7. Leave safe mode on, and do not clear anything during this first test

Driving:

8. Fix the iPhone in a holder. Open Live data and press **Start** while parked. Do not touch the phone while driving, or let a passenger do it
9. Keep the screen of live data open. Locking the iPhone or another app stops live data, unless it is on the Lock Screen
10. Park, press **Stop**, and share the live data log and the test report

Share the test report before you install a new version or restart the app: the last commands and answers are only kept in memory. The results of the hardware test, the live data reports and the connection history stay.

| Problem | Look at |
| --- | --- |
| Adapter not in the list | Turn on **Show all Bluetooth devices**; is another app or phone connected to it? |
| `BG-OBD-014` or "no usable channel" | "Services found" in the test report |
| `BG-OBD-004`, `BG-OBD-012` | The last commands and their times in the test report |
| `BG-OBD-006`, `BG-OBD-007` | Ignition, protocol, and the answer to `0100` |
| Values missing or slow | "without value", "polling" and "combined questions" in the test report |
| Connection lost while driving | Last line of the live data log, with the time |

## First result with a real adapter

December 29, 2026, V1.5.15 (build 50), iOS 27.0.1, Vgate iCar Pro Bluetooth 4.0, one car, from the test report of the owner.

| What | Result |
| --- | --- |
| Adapter | Found as `IOS-Vlink`, ELM327 V2.3, on `18F0`, `2AF0` and `2AF1` as expected |
| First attempt | The car did not answer (`BG-OBD-006`), with a message that says what to do. The engine was already running. The second attempt worked. Why the car was silent is not known. Since V1.5.16 the app asks once more by itself |
| Hardware test | Could not be started, because live data was still running. The screen did not say so; since V1.5.16 it does |
| Live data widget | The owner reports that it does not update, also not in CarPlay. iOS limits how often a widget is drawn; the app asks at most once per two minutes in the background |
| Car | CAN (11 bit), two modules, all lists of supported values read |
| Live data | 99 seconds, 8 values, 136 to 137 samples each, longest gap 1.0 second |
| Questions | 1097 asked, 1097 answered, 86 ms on average and 370 ms at most |
| Speed | About 11 questions and 11 values per second, each value 1.4 times per second. This is the old way, one by one; V1.5.16 is not in this result |
| Background | About three seconds in another app, with the Live Activity on; measuring went on |
| Transmission | This car lists neither `65` nor `A4`, so it does not give the position through standard OBD2 |

Not done in this test: reading fault codes, comparing the values with the dashboard or another scanner, the hardware test, a longer time in the background or locked, unplugging, and clearing.

### Second test, V1.5.16

The same day, adapter, iPhone and car, with V1.5.16 (build 51) in the mode *Performance*, from the test report of the owner. The engine was idling, with some throttle, and the car stood still.

| What | V1.5.15, one by one | V1.5.16, Performance |
| --- | --- | --- |
| Values chosen | 8 | 26 |
| Measured | 99 seconds | 37 seconds, 2000 samples |
| Questions per second | About 11 | 9.3 |
| Values per second | About 11 | 53.3 |
| Engine speed per second | 1.4 | 7.7 |
| Coolant temperature per second | 1.4 | 1.0 |
| Answer time, average and most | 86 and 370 ms | 101 and 140 ms; P95 120 ms |
| No answer in time | 0 | 0 |
| Longest time without a value | 1.0 second | 1.4 seconds for engine speed, 2.6 seconds for the slowest value |

- **Combined questions work** with this adapter and car: 331 asked, up to six values, never back to single questions. Both modules answer, mixed together. Some of these real answers are now a test
- **Connecting:** the car did not answer the first question again (`UNABLE TO CONNECT` after 4.7 seconds). The app asked once more by itself, and the car answered in 0.3 seconds
- **Fault codes:** no stored or pending codes. Module `7E9` did not answer the question for permanent codes, so the scan is partial, as it should be
- **Not explained yet:** once, all values waited for more than a second at the same time, while no answer took longer than 140 ms. iOS did not report a pause

The two tests had a different number of values and different moments, so this is not an exact comparison. The hardware test step **Live data speed**, which compares both ways one after the other, is not done yet. Also not done: comparing the values and codes with the dashboard or another scanner, the other modes, a long time locked, unplugging, and clearing.

### First drive, V1.5.16

The same day, adapter, iPhone and car, with 26 values in the mode *Performance*, from the test report of the owner.

| What | Result |
| --- | --- |
| Live data | 808 seconds measured while driving, 34,949 samples |
| Questions | 6207 asked, 6207 answered, 102 ms on average, 127 ms P95. The slowest answer took 3.0 seconds |
| Speed | 43.2 values per second over the whole drive, with engine speed 4.8 times per second. That includes about seven minutes in the background, where the app asks less often on purpose |
| Combined questions | 5790 asked, never back to single questions, never slowed down |
| Background | Three times, of 83, 40 and 292 seconds, with the Live Activity on. Measuring went on, and iOS did not report a pause |
| Longest time without a value | 5.1 seconds while connected |
| End | The Bluetooth connection was lost (`BG-OBD-003`) while the app was in the background. The app tried again, and stopped after ten seconds because the Live Activity was gone, as intended. The owner confirms that the car was parked at that moment |
| Widget | iOS was asked 79 times to draw it, of which 3 in the background. The owner reports that the widgets in CarPlay are slow |
| Live Activity | Works well, as reported by the owner |

An earlier session of 473 seconds, on the same connection list, also worked; its end is not in this report. Not checked: whether the values were equal to the dashboard. Only a passenger should do that while driving.

## From beta to final

Do these on the iPhone with the real adapter. The **Hardware test** does many of them. Afterwards use **Share test report**; the first six are ticked there automatically, for each connection separately.

- [x] Adapter connected and recognised *(V1.5.15, December 29, 2026)*
- [x] Car answered *(V1.5.15, at the second attempt)*
- [ ] Fault codes read, and equal to those of another scanner or app
- [x] Values read *(V1.5.16, December 29, 2026; not yet compared with the dashboard)*
- [x] Live data for 30 seconds *(V1.5.15, 99 seconds)*
- [ ] Live data speed: one by one and the chosen mode compared, and whether combined questions work *(V1.5.16 or later)*
- [ ] With safe mode on, clearing is not possible
- [ ] Fault codes cleared and checked (with safe mode off, and only when there is a code that may be cleared)
- [ ] The list of values is plausible: coolant temperature, RPM equal to the dashboard
- [ ] Pull out the adapter during live data: a clear message, no frozen values
- [ ] Switch Bluetooth off during a connection: a clear message, and connecting works again afterwards
- [ ] Refuse the Bluetooth permission: a clear message
- [ ] Disconnect and connect again right away
- [ ] Put the app in the background and return
- [ ] The saved session is with the right car
- [x] The report says which service, characteristics and kind of writes the adapter uses (expected: `18F0`, `2AF0`, `2AF1`)
- [ ] Stop during reading reacts at once, and reading again works
- [ ] Live data for five minutes, and once until the phone locks or the app goes to the background
- [ ] Clearing with the engine running is refused
- [ ] A vehicle with another VIN: saving and clearing are blocked
- [ ] Leave the adapter plugged in until it sleeps, then connect again

When all of this works, remove "(Beta)" in `SettingsView.swift`, `OBDViews.swift`, `VehicleDetailView.swift`, `DiagnosticsViews.swift` and the documentation.
