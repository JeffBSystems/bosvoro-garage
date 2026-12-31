# iPhone test of V1.5.30

The checks that only the owner can do, in the order that takes the least time. Nothing here has been done yet. The full list, also for older versions, is in [Testing](Testing.md#device-checklist).

- Fill in **OK**, **Fault** or **Not tested**. A check that you skip stays "Not tested"
- Write down with a fault: what you did, what you saw, and the code if there is one
- Share a test report only as the app makes it. Never a picture with a license plate, VIN, mileage or signing profile
- **Driving: a passenger does everything on the iPhone.** Live data and clearing never need a fault that you cause yourself. Do not clear codes just for this test

**iPhone and iOS:** ………… **Adapter:** ………… **Date:** …………

## 1. Install (15 minutes)

| # | Check | Issue | Result |
| --- | --- | --- | --- |
| 1.1 | Make a full backup in the installed version and keep it outside the app | | |
| 1.2 | Build with Xtool and install over it. Write down errors and warnings | | |
| 1.3 | Settings shows V1.5.30. All cars, photos, documents, costs and maintenance are there | | |
| 1.4 | The app asks for the terms again. Navigation is off, and the scanner is as you left it | | |
| 1.5 | Close the app completely and open it again: still everything there | | |

## 2. At a table (30 minutes)

| # | Check | Issue | Result |
| --- | --- | --- | --- |
| 2.1 | **App Signing:** the date is that of the profile of Xtool, and the time left is right | #125 | |
| 2.2 | Turn a switch there on and off about ten times quickly: the last state stays, also after closing the app | #123, #131 | |
| 2.3 | Turn notifications off in the iOS Settings and return: the page says that nothing is planned. Turn them on again: planned | #123, #131 | |
| 2.4 | Maintenance reminders are still there after this | #123 | |
| 2.5 | **Navigation** in airplane mode, before opening the page: accept every point; the button stays gray and the app says why | #132 | |
| 2.6 | Airplane mode off: the button works, and the points are still on. Try once with only Wi-Fi and once with only mobile data | #132 | |
| 2.7 | Tap the map: the keyboard opens, with your saved places under the search bar. Type an address and tap Search: the results are in the same small list, which scrolls, and the map stays visible. Move and zoom: no keyboard | #140 | |
| 2.8 | Microphone, first time: go to the Home Screen while iOS asks for permission, allow it, return: the orange dot stays off | #121 | |
| 2.9 | Say an address: the words appear and it searches after a short silence. Say nothing: it stops | #121 | |
| 2.10 | Tap the microphone ten times quickly; get a call while listening; connect and disconnect a headset. The app keeps working, and music sounds as before | #121 | |
| 2.11 | Settings > OBD2 scanner: turn off safe mode and cancel at Face ID: it stays on. Do it completely: off. Turn it on again | #110 | |
| 2.12 | Widgets: turn off payments, and then all widgets: each widget follows | #45 | |
| 2.13 | Add a car, a refill, maintenance with a photo, and an expense. Change and delete one of each | | |
| 2.14 | Make a maintenance PDF, an inspection PDF and a sales file. Logo, pages and photos are right, and what you turned off is not in it | | |
| 2.15 | Make a full backup and export the database. Both can be opened or shared | | |
| 2.16 | Use the app for a minute in Dutch, once in Arabic, in the dark, with the largest text and with VoiceOver | | |
| 2.17 | Simulated adapter: read the car, live data, gauges, stop. Everything says simulated | | |
| 2.18 | **App lock** on, *Immediately*. Unlock with Face ID and swipe to the Home Screen at the same moment, about ten times. The app switcher never shows your data, and the app asks again when you return | #81 | |
| 2.19 | The same with a wrong face and then the passcode: after the right passcode the app opens once, without asking twice | #81 | |
| 2.20 | Choose an address. The **star** saves it at the first tap and turns yellow, tap again and it is gone. The **cross** closes it at the first tap and the map goes back to where you are. Do both ten times, also right after choosing | #140 | |
| 2.21 | **Icon on the map** (the car button), without the scanner: choose each icon, another color, each size and a photo of your own. The map shows it as soon as you close the list, also with a route and during directions, and after closing the app. **Satellite map** in the menu works | #141 | |
| 2.22 | The version is at the bottom of each page, under the brand. Tap it: the changelog opens, and Done closes it | | |

## 3. Driving, with a passenger (45 minutes)

| # | Check | Issue | Result |
| --- | --- | --- | --- |
| 3.1 | Start with a short route that you know. The map follows, and the turns, distances and streets are right | | |
| 3.2 | The voice says each turn in time, in the right language. Music comes back at the old volume | | |
| 3.3 | Leave the route on purpose: a new route within about ten seconds | | |
| 3.4 | Lock the screen, or open another app: the voice goes on | | |
| 3.5 | Your speed is close to the dashboard and turns red just above the limit. The limit fits the signs, or there is a dash | #127 | |
| 3.6 | Turn **Show speed limits** off and on: the limit is back within seconds | #126 | |
| 3.7 | A drive is recorded by itself. **Stop** while the car drives: no new drive starts at a traffic light or after a tunnel | #119 | |
| 3.8 | Park for more than three minutes and drive on: a new drive starts | #119 | |
| 3.9 | Turn off **Record drives by itself** during a drive: it stops and is saved | #119 | |
| 3.10 | Open **Delete all drives** while standing still, drive off, then confirm: the new drive stays | #129 | |
| 3.11 | Arrive: the app says so. The location arrow of iOS goes away after a while | | |
| 3.12 | A passenger taps **Start** while the car already drives: distance and time start at zero, and the time that the car moved is never longer than the drive | #136 | |
| 3.13 | A route of more than 30 minutes, with a tunnel or parking garage if possible: directions do not stop while the car drives | #138 | |
| 3.14 | Turn off the location for the app in the iOS Settings and on again: the speed comes back, or the app says what is wrong with a button to try again | #137 | |
| 3.15 | Park with directions on and do not tap Stop: the location arrow is gone after about half an hour | #138 | |
| 3.16 | The car on the map points the way you drive, also in a bend and when you turn the map. At a traffic light it does not spin | | |
| 3.17 | Speed limits on for at least 20 minutes: in a town, outside it and on a motorway. Compare the limits with the signs. Also drive ten minutes in the Netherlands with mobile data off: the limits stay. After the drive tap the sign and share the report. Note: how much was shown, the reasons and the failed questions | #143 | |
| 3.18 | Directions through corners, a roundabout and a traffic light: the map turns with the car without a clear delay, does not jump and stays still at the light. Drag the map: it stays there until you tap the arrow | #144 | |
| 3.19 | Turn navigation off. Open every tab, the scanner and Autodoc: the location arrow of iOS stays away, and nothing asks for your location. Turn it off while a route is shown: the arrow goes away within a few seconds. Delete nothing for this test | #145 | |

## 4. Adapter, parked (45 minutes)

Outside or with good ventilation when the engine runs. Safe mode stays on.

| # | Check | Issue | Result |
| --- | --- | --- | --- |
| 4.1 | Connect ten times with some time in between: it works each time | | |
| 4.2 | Read the car. Stored, pending and permanent codes each say read, not supported or not read | | |
| 4.3 | Do the whole **Hardware test**, also the step **Live data speed**. Share the report | #81 | |
| 4.4 | Read again and take the adapter out halfway: no tick at *Fault codes read* and *Values read* | #130 | |
| 4.5 | Connect and disconnect quickly: nothing connects later by itself | #81 | |
| 4.6 | Live data with **only** coolant temperature, engine off, ignition on: it stops after about ten minutes | #52 | |
| 4.7 | The same, take the adapter out for 20 seconds after eight minutes: it still stops about ten minutes after the start | #41 | |
| 4.8 | Take the adapter out and put it back during live data: the same car goes on. If you have a second car: the values are never mixed | #47 | |
| 4.9 | Live data 15 minutes with another app open, and 15 minutes with a locked screen. Share the report, also if it goes well | #50 | |
| 4.10 | Compare engine speed, speed and coolant temperature with the dashboard | | |
| 4.11 | Live data 30 minutes in front and 30 minutes with a locked screen, about six values, **Performance**. Note from the report: values per second, answer times and gaps; and from iOS: battery use, whether the iPhone gets warm, and whether scrolling stays smooth | #81, #50 | |
| 4.12 | Open the log of 4.11 under **Live data logs** and share it: the first row says start, the last row stop, and the time in between has no gap that the report does not mention | #81 | |
| 4.13 | In the car with the impossible values: engine running, live data with fuel trims, timing, throttle position and intake pressure. The warning appears within about ten seconds and is in the report. In a car with normal values there is no warning | #139 | |
| 4.14 | Give two cars their own icon under **Icon on the map**. Connect with the first car and open Navigation: its icon is there. Disconnect: the icon of the car chosen at **Without the scanner** is there. The same with the second car | #141 | |
| 4.15 | Read codes and start live data in the first car, then in the second. The page of each car shows only its own results, reports, logs, connections and tests, also after closing the app. **Workshop** shows both with their names. Do not clear codes for this test | #142 | |
| 4.16 | **Read the car**, then **Available values**, then share the test report. It says for each module what it calls itself, or that it gave no name, and what the car says about the transmission. Do this in each car | | |
| 4.17 | Live data: try each dashboard. Only values of this car are in it. Search for a value, close the app and open it again: your choice is still there | | |
| 4.18 | Tap a live value: the graph moves every second. Take the adapter out for 20 seconds: there is a gap in the line, not a straight line | | |
| 4.19 | Choose intake and barometric pressure, torque and fuel rate if the car gives them. The calculated values stand apart, are believable, and disappear when you take the adapter out | | |
| 4.20 | **The car's own tests**: read the results. Share the report, also if the car gives none | | |
| 4.21 | Compare the speed in the report with the test before: about 9.4 questions per second with engine speed and speed | | |
| 4.22 | **Fault code library** on the Diagnostics page of a vehicle, in airplane mode: search for `P0301`, for the word for injector in your language, and for `P1234`. The first two give causes and checks, the last one says that it is a code of the maker. A saved result opens the same page | | |

Not to be caused on purpose: #12 (a module that only answers later) can only be judged when it happens. Stay with the simulated adapter for clearing.

## 5. Last (15 minutes)

Only with the backup of 1.1 outside the app.

| # | Check | Issue | Result |
| --- | --- | --- | --- |
| 5.1 | Start a drive and choose **Erase all data**: the location arrow goes away and everything is empty | #117 | |
| 5.2 | Close and open the app: no place, drive, report or adapter comes back | #116, #117, #128 | |
| 5.3 | Restore the backup: all cars, photos, documents and costs are back. Places and drives are not in it, and the app says so | | |
| 5.4 | Settings > Diagnostics: share the error log if there is something in it | | |

## Not possible to cause on an iPhone

| Issue | Why | What to do |
| --- | --- | --- |
| #133, #135, and a part of #116 and #128 | Need a damaged or unreadable file | If the message ever appears: can you read all of it, and does **Show the older data** ask first? |
| #124 | Only in the night that the clock goes back | Nothing. Tested with a calendar |
| #125, other forms of a profile | Xtool may never make one | 2.1 is enough for your own build |

## After the test

Every issue whose checks are OK can be closed, with the date, the iPhone and the version. A fault goes back to its issue or gets a new one. V1.5.30 is only released after the owner agrees.
