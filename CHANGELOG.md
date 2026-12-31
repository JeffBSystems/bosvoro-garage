# Changelog

Small improvements and fixes get V1.0.1, V1.0.2 and so on (V1.0.11 follows V1.0.10), larger features V1.1 and major updates V2.0.

## V1.5.30

Follows V1.5.20. This version was called V1.5.21 while it was made.

- **Navigation in the app:** Tap **Start navigation** and the app itself guides you: the next turn at the top, a map that follows you with traffic, and your arrival time at the bottom. The voice tells you in time, also with another app open or the screen locked
- **New route:** If you leave the route, the app looks for a new one. If that fails, the old one stays and the app tries again
- **Speed:** Now two small circles, the speed limit and your own speed. Yours turns red as soon as you go over the limit
- **Apple Maps:** Still there with **Open in Apple Maps**, for example for CarPlay
- **Search on the map:** Tap the map or the small bar above it and type a place or address
- **Addresses under the search bar:** The list now opens as a small scrolling list under the search bar, and the map stays in view. While you type you see your own saved places; the app still only searches after you tap Search
- **Star and cross:** Are large enough to press now. The star saves an address right away, and the cross closes it (#140)
- **Icon on the map:** Choose the blue dot, an arrow, a station wagon, a small city car or your own photo, with your own color and size. The car points the way you drive
- **Icon per car:** Give each car its own icon. With the OBD2 scanner connected, the map shows the icon of that car. Without the scanner it shows the car you choose
- **Icon always there:** The icon you choose is on the map right away, with or without the scanner or a route. The station wagon has a new drawing that is easier to see (#141)
- **OBD2 per vehicle:** Results, live data, logs, connections and tests on the page of a vehicle are only from that vehicle. Workshop shows all vehicles, with the name of each. If the car gives its own identification number, that decides, and the app never guesses (#142)
- **Limits along the road:** The app asks the server again sooner when it is busy, asks earlier for the road ahead and remembers the roads it already has. A road in the other direction next to yours no longer counts. If there is no limit, the app says why; tap the sign for more (#143)
- **Dutch speed limits in the app:** The limits of almost all roads in the Netherlands, from Rijkswaterstaat, are now in the app. They work without internet, and your location then does not go to the server for speed limits. Elsewhere, or where the app is not sure, it still asks that server (#143)
- **Smoother map:** The map and the car follow the real driving direction, move evenly from one GPS measurement to the next and stay still when you stand still (#144)
- **Location only for navigation:** One lock now guards everything that uses your location. As long as navigation is off, the app does not ask for it and does not use it, and a website in the app, such as Autodoc, cannot ask for it either. The privacy policy and the terms say so, and also that the app looks on every page whether you are driving once navigation is on (#145)
- **Version at the bottom:** Every page shows the version under the brand. Tap it for the changelog
- **New look:** The destination, the buttons on the map and the route are clearer, and there is a satellite map
- **Say a destination:** Tap the microphone and say where you want to go. After a short silence the app searches by itself
- **App Signing:** **Settings > App Signing** shows until when iOS opens the app, with the days and hours left. The date comes from the app itself; if it cannot be read, it says **Unknown**
- **Notifications before it expires:** 3 days, 24 hours and 6 hours before, each with its own switch. The Dashboard warns in the last three days. After you sign the app again, the new date and notifications follow by themselves
- **Planned or not:** The page shows whether iOS has really planned these notifications, and what to do if not. They no longer depend on your data being readable, and the time is exact in the night that the clock changes (#123, #124, #125). iOS decides whether and when a notification appears
- **Navigation terms:** Navigation has its own terms now ([text](NAVIGATION-TERMS.md)), like the OBD2 scanner. It is off until you accept every point, also if you had it on before. You find it on the Navigation page and under **Settings > Navigation**
- **No internet:** The button to turn on navigation is gray, and the app says why. It stays gray until iOS reports a connection (#132)
- **Terms and privacy policy:** Now cover directions in the app, and the microphone, which is only on after you tap it. That is why the app asks you to accept the terms again
- **Microphone:** Stays off if you leave or cancel while iOS asks for permission, stops during a call or when a headset connects or disconnects, and puts the sound back as it was (#121)
- **Deleting:** Places, drives and OBD2 reports that you delete stay deleted, and new ones are kept, also when the app could not read its file at that moment and was closed after it (#116, #128). A drive that just started stays when you delete all drives (#129). If the list of your changes itself is damaged, the older data stays hidden with a clear message instead of bringing back what you deleted, and you choose whether to show it (#133)
- **Erase all data:** First stops the GPS, the microphone and every pending request, so nothing can come back (#117). If a part could not be erased, older drives, OBD2 history and live data logs also stay out of sight after a restart, and the message stays until they are really gone (#135, #116)
- **Drives:** After **Stop**, a new drive only starts by itself once the car has really stood still for three minutes; a tunnel or a changed clock does not count. Turning off automatic recording also stops a drive that started by itself, and old or impossible GPS measurements no longer count (#119). A drive that you start yourself never includes what was before the start (#136)
- **Position:** If iOS stops sending your position, the app starts it again by itself, and tells you if that keeps failing (#137). Directions no longer stop after half an hour of driving when iOS does not give the speed (#138)
- **Live data log (Beta):** Is now written in the background, so slow storage no longer holds up measuring. The file looks the same
- **Graph per value (Beta):** Tap a live value for its graph, the lowest, highest and average, how often it is measured and which module gives it. A break in the line means that nothing was measured then
- **Dashboards for live data (Beta):** Fixed choices for the engine, turbo, fuel, transmission, battery and emissions, with only the values that your car gives. The list is in groups with a search field, and the app remembers your own choice
- **More live values (Beta):** 25 more values if your car gives them, such as torque, throttle and pedal positions, measured lambda, fuel rail pressure, catalyst temperatures, injection timing and hybrid battery
- **Calculated values (Beta):** Boost pressure, engine torque and power, and fuel consumption. They stand apart from the measured values, say how they are calculated, and only show while the values behind them are live
- **Fault code library:** Look up more than 950 general fault codes by code or word: what they mean, possible causes, what you can check and when to stop driving. Also from a result of the scanner. Works without internet and without the scanner. Codes of a maker are named as such, and the app does not guess what it does not know
- **The car's own tests (Beta):** Read the last results of the tests that the car does on its own exhaust and fuel systems, with the limits of the maker. The app starts no test
- **Names of modules (Beta):** After reading the car the app shows what each module calls itself. If a module gives no name, the app says so and does not guess
- **Transmission in the report (Beta):** The test report says whether the car gives the gear or selector position. If not, the app does not estimate one. **Available values** also adds answers that the app cannot decode yet, as raw data, for research
- **Impossible values (Beta):** Some cars send fuel trims, timing or throttle position differently from the standard. If such a number cannot be right while the engine runs, the app now warns you on the screen and in the reports. The number itself stays as received (#139)
- **App lock:** If Face ID answers just after you left the app, the screen stays covered, and the lock still follows the time you chose (#81)
- **Speed limits:** A strange rule in OpenStreetMap no longer stops the app, and limits for one direction at certain times are used (#118). Turning limits off also cancels a pending question, and turning them on again asks right away (#126). Roads with changing signs (#127) and missing pieces of a road on the map (#134) show no limit
- **Records:** Totals and records stay complete after 2,000 drives, and the highest speed of the scanner is only saved while navigation is on (#120, #122)
- **Test report (Beta):** *Fault codes read*, *Values read* and *Fault codes cleared* always belong to the last attempt, also if that one failed (#114, #130)
- **Notification settings:** Two quick changes are both kept, and the page follows your choice in the iOS Settings (#131)
- **Backup:** The app now says that places, drives and records of the navigation are not in a backup

Your data stays as it is.

## V1.5.20

- **Speed and speed limit:** See how fast you drive and, where it is known, the speed limit. Limits come from OpenStreetMap and can be wrong or missing; the signs count
- **Drives:** Drives are recorded by themselves once you drive with the app open, also when you then switch to another app. The app does not keep the road you took
- **Records:** Your highest speed with GPS and with the OBD2 scanner, the distance of today, this week and in total, your longest drive and more
- **Places:** Save home, work and favorites. Recent destinations are there too
- **Voice:** The app can say the route, the speed limit when you drive too fast, and the end of a drive. Apple Maps gives the directions
- **Terms and privacy:** Navigation is an aid and the driver is responsible. The app asks you to accept the terms again, and to turn navigation on again

Your data stays as it is.

## V1.5.19

- **Navigation:** search for a place or address, see the route on the map with the travel time and distance, and start the navigation in Apple Maps
- **Your choice:** navigation is off until you turn it on. The app first says what Apple receives, and stores no destinations or locations
- **Privacy policy:** now covers navigation and your location. That is why the app asks you to accept the terms again

Your data stays as it is.

## V1.5.18

- **Inspections:** now in **Workshop**, at the top of Work, with the number of active inspections. Everything works as before
- **Navigation:** a new page in the bar at the bottom. There is nothing to use yet; it says **Soon available**

Your data stays as it is.

## V1.5.17

- **Safe mode (Beta):** if you cancel while the app asks for Face ID, or the scanner is turned off in the meantime, safe mode always stays on
- **Fault codes (Beta):** if only the permanent codes could not be read, the app now also says that there are no stored or pending codes. The warning is clearer
- **Hardware test (Beta):** the step Live data speed only passes after two complete measurements. Before, it could also pass if live data stopped early
- **Live data (Beta):** in the background, no value is asked for more often than intended. With a slow connection, slow values are asked for less often too
- **Test report (Beta):** clearer after a lost connection, with the last commands from before that moment. It says which fault codes were read, and how many values really went together in one question

Your data stays as it is.

## V1.5.16

- **Faster live data (Beta):** engine speed, vehicle speed and throttle are now asked for more often than slow values such as temperatures. No value is forgotten, also with a slow adapter
- **Several values in one question (Beta):** if your car and adapter can do it, the app reads up to six values at once. If the answers are not reliable, it goes back to single questions by itself. How much faster it gets depends on the car and the adapter
- **Live data speed:** choose Battery Saver, Balanced or Performance in **Settings > OBD2 scanner**. In the background, or with a slow or unstable connection, the app asks less often by itself
- **Gauges:** move faster and more evenly. An empty gauge says why: waiting, not live, no value or not supported. You can turn off the smooth movement; numbers and log files always show what was measured
- **Connection health and reports:** questions and values per second, median and P95 answer time, answers that came too late, and the longest time without a value. The hardware test has a new step that compares the speed with the old way
- **Scanner warning:** now says that the first tests with a real adapter and car went well, but that not everything has been tested yet
- **Connecting to the car (Beta):** if the car does not answer the first time, the app asks once more by itself. Before, you had to connect again
- **Hardware test (Beta):** the screen says why the test cannot start. If live data is still running, you can stop it right there. Before, the buttons were only gray
- **Test report:** keeps the reason why an earlier attempt to connect failed. It also says how often iOS was asked to draw the Live data widget. iOS decides whether and when it does; the Live Activity is the one that follows every second

Your data stays as it is.

## V1.5.15

- **Transmission position (Beta):** live data and scans show **P / N** or **D / R** of an automatic, if the car gives it. Standard OBD2 does not tell P from N, or D from R
- **Current gear (Beta):** the gear that the car reports. 0 means no gear, which can also be when standing still in D
- **Only when it is really there:** a car can list these values without giving the position. The app checks that once when it connects, and then shows them as not supported
- **Test report:** contains the raw answers about the transmission
- The simulated adapter shows both during its drive

This only reads. Your data stays as it is.

## V1.5.14

- **Safe mode for the OBD2 scanner (Beta):** the scanner only reads, and fault codes cannot be cleared. It is **on by default**, also after this update
- **Turning it off:** in **Settings > OBD2 scanner**. The app asks twice, and also for Face ID, Touch ID or your passcode if the app lock is on. If you cancel or are not recognized, safe mode stays on
- **Turning it on** works right away. It also turns on again when you turn off the scanner or erase all data
- With safe mode off, all the earlier checks before clearing stay

Your data stays as it is.

## V1.5.13

- **Regenerate PDF:** after you create a PDF, the same list has a **Regenerate PDF** button. Change the settings, such as the language, photos or private details, and make it again without closing the screen. This works for every report: inspections, maintenance, the sales dossier, costs, mileage, parts, tools and the others
- After a change, **View PDF** and **Share or save PDF** come back when the new PDF is ready, so you do not share one with the old settings by mistake
- If making it again fails and the settings are the same, the PDF you had stays

Your data stays as it is.

## V1.5.12

- **Restore a full backup:** a photo or document that is missing in the backup stays missing. Before, another file on the iPhone with the same name could end up with the restored record ([#104](https://github.com/JeffBSystems/bosvoro-garage/issues/104))
- **Restore an SQL file:** it has no photos or documents, so the ones on the iPhone are used, as before. If one of them changed or disappeared after the check, nothing is restored and the app says so ([#104](https://github.com/JeffBSystems/bosvoro-garage/issues/104))
- **PDF files:** a very long title of planned maintenance goes on on the next page instead of falling off the page. An attachment always has at least half a page, also below a very long title ([#105](https://github.com/JeffBSystems/bosvoro-garage/issues/105))
- **OBD2 scan (Beta):** if the permanent fault codes could not be read, the result and the saved scan no longer say that there are no fault codes ([#106](https://github.com/JeffBSystems/bosvoro-garage/issues/106))

Your data stays as it is.

## V1.5.11

- **New name of the maker:** Bosvoro Garage is now made by **JeffB Systems**, everywhere in the app, its texts and the documentation. It is the same maker; only the name and the address on GitHub are new
- **License:** still the GPL-3.0. The additional terms now say in more words that the credit to JeffB Systems always stays visible, in every copy and every new release
- **Downloads:** the README shows how often the releases were downloaded. GitHub counts that; the app itself still counts and sends nothing
- Your data stays as it is

## V1.5.10

- **Photos and documents:** **Save** waits until a photo, scan or PDF is ready, and **Cancel** asks first. Before, it could get lost without a message if you saved a new record too soon ([#98](https://github.com/JeffBSystems/bosvoro-garage/issues/98))
- **Project tasks:** the title, warning and specification are no longer shown twice if the app is not in English ([#99](https://github.com/JeffBSystems/bosvoro-garage/issues/99))
- **Dashboard:** **Active inspections** always opens the active inspections. An earlier filter or search could hide them ([#100](https://github.com/JeffBSystems/bosvoro-garage/issues/100))
- **Languages:** the button for the OBD2 scanner on the Dashboard and the text below the button of an inspection report follow the language of the app ([#101](https://github.com/JeffBSystems/bosvoro-garage/issues/101))
- **PDF files:** a safety text or warning that is longer than a page is complete. Before, the end was missing ([#102](https://github.com/JeffBSystems/bosvoro-garage/issues/102))
- **Inspections:** the filter button shows when a filter is on
- **Maintenance:** **Start over** also clears the standard service that you picked
- **Cleanup:** code that was no longer used is gone

Your data stays as it is.

## V1.5.9.2

### PDF files

- **Private notes:** a tool report without private details no longer has the notes of maintenance, inspections, calibrations and loans. The kind of work and the date stay ([#90](https://github.com/JeffBSystems/bosvoro-garage/issues/90))
- **Results:** a check or defect with a very long name keeps its result, such as failed, if the name goes on to the next page ([#91](https://github.com/JeffBSystems/bosvoro-garage/issues/91))
- **Missing photos:** a report now says so if a photo of a tool, part, project, procedure or pre-trip check is missing or damaged, instead of leaving it out ([#95](https://github.com/JeffBSystems/bosvoro-garage/issues/95))
- **Files:** every PDF gets its own place, so two reports of the same inspection never replace each other. If a new file cannot be put in place, the old one stays ([#96](https://github.com/JeffBSystems/bosvoro-garage/issues/96))

### Mileage and fuel

- **Fuel use:** a refill without a mileage now stays at its own time of the day. If the times and mileages of a day contradict each other, that stretch does not count, instead of giving a wrong number ([#92](https://github.com/JeffBSystems/bosvoro-garage/issues/92))
- **Verified readings:** **Verified** and **Ignored** belong to one mileage on one day. If you change either of them, the app checks the reading again. Changing only text keeps your choice ([#93](https://github.com/JeffBSystems/bosvoro-garage/issues/93))
- **Clearing the mileage:** the app then follows the mileage history right away. Without a history it stays unknown ([#94](https://github.com/JeffBSystems/bosvoro-garage/issues/94))

### OBD2 (Beta)

- **Hardware test:** a live data log only passes if it also has its first line and the times never go back ([#62](https://github.com/JeffBSystems/bosvoro-garage/issues/62))

Your data stays as it is. A reading that you verified before and changed later stays verified, because the app cannot see that afterwards. You can check it in the mileage history.

## V1.5.9.1

- **PDF files:** the top of every page now has the current logo of Bosvoro Garage, the same as in the app, instead of the old flat one ([#89](https://github.com/JeffBSystems/bosvoro-garage/issues/89))

## V1.5.9

- **PDF files:** every report, dossier and scan now only carries the name Bosvoro Garage, at the top, at the bottom and in the properties of the file. The maker and Bosvoro Automotive stay in the app itself
- **Always your data:** the app no longer stops at the start if it cannot read its own name and links. It says so above the credits, and everything else keeps working ([#88](https://github.com/JeffBSystems/bosvoro-garage/issues/88))
- Your data stays as it is

## V1.5.8

### Privacy

- **Widgets:** the app and its widgets only share a folder that belongs to Bosvoro Garage. If the signing profile also has the App Group of another app, that one is never used. Without the right group the widgets stay empty ([#84](https://github.com/JeffBSystems/bosvoro-garage/issues/84))
- **Erase all data:** says so when saved exchange rates could not be removed, remembers it, and removes them with **Try again**. A download that was still busy no longer puts them back ([#86](https://github.com/JeffBSystems/bosvoro-garage/issues/86))

### Stability

- **Country, language and currency:** a report, invoice or other task in the background keeps the choice it started with, also if you change it halfway. Reading and changing them at the same moment could stop the app ([#85](https://github.com/JeffBSystems/bosvoro-garage/issues/85))
- **Import:** a file that is too large is refused before it is copied, and copying stops at the limit if the size was missing, wrong or grew. Nothing half copied stays behind. SQL files can be 200 MB, documents and invoices 25 MB. Full backups can be larger, as before ([#87](https://github.com/JeffBSystems/bosvoro-garage/issues/87))
- **Live data widget:** if saving fails once, the app tries again soon instead of waiting up to ten minutes. If the last message cannot be saved when live data stops, old values no longer stay there as live ([#82](https://github.com/JeffBSystems/bosvoro-garage/issues/82))
- Closing a screen also stops reading an invoice or making a report that it was waiting for
- Three errors that were passed over now end up in the error log: exchange rates that cannot be saved, a folder with temporary files that cannot be read, and the original of a scan that cannot be read

## V1.5.7

- **Swift 6:** the whole app, the widgets, the Live Activity and the tests now use the Swift 6 language mode. The compiler checks much more strictly that parts of the app that work at the same time do not get in each other's way
- **Bluetooth (Beta):** the compiler now checks that every message of the adapter is handled on the main thread. What is sent to the car stays the same
- **Live data widget, simulated adapter:** the coming ten minutes are ready before the app leaves the screen, and are no longer replaced by a single value after two minutes. With a real car the widget still follows the pace of iOS; the Lock Screen is the place for live values ([#82](https://github.com/JeffBSystems/bosvoro-garage/issues/82))
- Nothing else changes in how the app works, and your data stays as it is

## V1.5.6

- **Hardware test (Beta), connect again:** a check of the car that was overtaken by a newer connection no longer changes anything for that newer connection. A new connection counts as another car until the app has read exactly the same identification number, also if you stop or disconnect during that check, or if it takes too long ([#59](https://github.com/JeffBSystems/bosvoro-garage/issues/59))
- **Building the app:** no more warning about the header of a live data log, which would be an error in the Swift 6 language mode. The log files stay exactly the same ([#79](https://github.com/JeffBSystems/bosvoro-garage/issues/79))

## V1.5.5

### OBD2 (Beta)

- **Connection history:** cleaning up by date no longer loses newer connections, measurements and tests that could not be written earlier, for example because storage was full. It only counts as done when what stays is really in the file, and the app tries again later ([#73](https://github.com/JeffBSystems/bosvoro-garage/issues/73))
- **Hardware test, connect again:** only passes if the car gives exactly the same identification number just before and just after. Another car, no number or an incomplete answer gives *Not tested*, and the next steps start a new test. The numbers stay in memory and are in no report ([#59](https://github.com/JeffBSystems/bosvoro-garage/issues/59))
- **Hardware test, log file:** a file that was cut off anywhere no longer counts, also not if it stopped halfway through the last number ([#62](https://github.com/JeffBSystems/bosvoro-garage/issues/62))
- **Hardware test, evidence:** technical details of a test are only kept as long as the test itself is in the list ([#74](https://github.com/JeffBSystems/bosvoro-garage/issues/74))
- **Searching for an adapter:** ends with a message if Bluetooth does not get ready within ten seconds, and has a button to stop. The time that iOS asks for permission does not count. If Bluetooth restarts, found adapters disappear and the search goes on when it is back in time. A late message no longer puts an old adapter in the list ([#75](https://github.com/JeffBSystems/bosvoro-garage/issues/75))
- Connecting again after a restart of Bluetooth asks iOS for the adapter anew
- If the history file was damaged and is gone now, the app saves again instead of keeping the message

### Exchange rates

- A good rate that was already found is used if the connection drops while the app still waits for the European Central Bank ([#76](https://github.com/JeffBSystems/bosvoro-garage/issues/76))
- A rate between two currencies uses the last day on which both were published, and never mixes two days. Without such a day the app asks the second source, or you enter the rate yourself ([#77](https://github.com/JeffBSystems/bosvoro-garage/issues/77))

## V1.5.4

- **OBD2 scanner:** the button for a real adapter is grey while Bluetooth is off, restarting, not available or not allowed, with the reason next to it. It works again by itself as soon as Bluetooth does. In airplane mode only Bluetooth itself counts, so with Bluetooth on you can connect. The simulated adapter and everything you saved stay available
- **Faster exchange rates:** a rate that was downloaded before appears at once, with its date and source, and the app quietly checks for a newer one. If the European Central Bank is slow, the app no longer waits for it but asks the second source as well. Looking up a rate takes eight seconds at most, and you can enter your own rate without waiting ([#69](https://github.com/JeffBSystems/bosvoro-garage/issues/69))
- **Add session:** the button on an empty OBD2 diagnostics page is a normal button again instead of a thin blue line. The same button under Tires and Specifications is fixed too ([#70](https://github.com/JeffBSystems/bosvoro-garage/issues/70))
- **Turning off the scanner** asks first, with *Cancel* and *Turn off*. Saved scans, reports and known adapters stay ([#71](https://github.com/JeffBSystems/bosvoro-garage/issues/71))
- **Haptic feedback off** now also covers the switches in the app. iOS itself can still vibrate, for example with a long press ([#72](https://github.com/JeffBSystems/bosvoro-garage/issues/72))

## V1.5.3

### Hardware test

- **One car, one test:** each time you connect, a new test starts. Connecting again as part of the test stays in the same one, and so does an automatic new connection if the app can confirm that it is the same car. A shared report keeps the evidence of its own connection ([#59](https://github.com/JeffBSystems/bosvoro-garage/issues/59))
- **Background:** only passes with real values from the car, without a long gap. An adapter that answers without values is no longer enough ([#60](https://github.com/JeffBSystems/bosvoro-garage/issues/60))
- **Stop always wins:** a test that you stop no longer opens the connection again, never becomes *Passed* afterwards, and does not stop work that started later ([#61](https://github.com/JeffBSystems/bosvoro-garage/issues/61))
- **Log file:** checks the measurement of this test, with every file it has and the exact number of measurements ([#62](https://github.com/JeffBSystems/bosvoro-garage/issues/62))
- **Fault codes:** stored, pending and permanent codes each count. A car without permanent codes still passes, and the report says so ([#68](https://github.com/JeffBSystems/bosvoro-garage/issues/68))
- **Available values:** if the car does not give a complete list of what it supports, the step is no longer passed, and the values that are missing are listed as not known instead of not supported ([#67](https://github.com/JeffBSystems/bosvoro-garage/issues/67))

### Other fixes

- **Exchange rates:** the app converts with exactly the rate that you confirmed. You can only confirm when looking up a rate has finished ([#65](https://github.com/JeffBSystems/bosvoro-garage/issues/65))
- A rate with a date that is still to come, or a date that does not exist, is refused and never replaces a good one ([#64](https://github.com/JeffBSystems/bosvoro-garage/issues/64))
- **Connection history:** what you delete stays deleted if the history could not be read at that moment, and the lists keep their maximum length ([#63](https://github.com/JeffBSystems/bosvoro-garage/issues/63))
- Preparation for V1.6: the line of a graph never joins what was measured before and after a gap ([#66](https://github.com/JeffBSystems/bosvoro-garage/issues/66))

## V1.5.2

- **OBD2 scanner terms:** the scanner has its own terms, with the warnings, safe use, the adapter, what results mean, clearing fault codes, live data and liability ([text](OBD2-TERMS.md)). They replace the extra conditions in the terms of use, and apply during the beta and after it
- You find them under **Settings > OBD2 scanner** and next to the terms of use
- The scanner is off after this update until you accept the new terms. Saved scans, reports and known adapters stay

## V1.5.1

### Exchange rates

- **Looks up the rate:** choose another currency and the app finds the rate by itself, for every currency that one of the two sources has. It shows the date, the source and an example before anything is converted
- The European Central Bank comes first. For currencies it does not have, such as the ruble or the dirham, or if it cannot be reached, the app uses the open project currency-api
- Only a general list of rates is downloaded. Your amounts and currencies are not sent
- A rate that is more than ten days old is refused. Without internet, or if you want the rate of your bank, you can still enter it yourself. What you typed is not replaced

### Terms, privacy and license

- **Terms of use:** clearer about what is and is not excluded, your rights as a consumer, minors, services and names of others, changed versions, courts and how the terms and the license fit together
- **Privacy policy:** says exactly what goes to which service, how long logs are kept, who is responsible, what the app never asks for and what your privacy rights are
- **License:** still GPL-3.0. The additional terms now also say how warranty and liability work, and `NOTICE.md` explains selling, contributions and third parties
- The terms changed in a way that matters, so the app asks you to accept them again. The OBD2 scanner keeps its setting

### Fixed

- **Erase all data** now also removes the cookies and other files that the Autodoc page kept in the app (#58)

## V1.5

All of this is part of the OBD2 scanner (Beta) and was tested with a simulated adapter only.

- **Hardware test:** thirteen steps that show what works with a real adapter and car. The app does nine by itself: adapter and protocol, vehicle identification number, fault codes, freeze frame, available values, live data, log file, stopping while reading, and connecting again. Four are done together with you: Lock Screen, background, unplugging the adapter and stopping when the engine is off
- Each step ends as passed, failed, skipped or not tested, has a time limit and can be stopped. The test only reads: it has no way to clear fault codes, and clearing is blocked while it runs. A test with the simulated adapter is marked as simulated everywhere
- **Connection health:** answer time, questions without an answer, lost connections, connected time and signal strength. It counts what is asked anyway and sends nothing extra to the car
- **Available values:** asks the car once for each value it says it supports, for each module, and keeps works, no value, refused, no answer in time and unreadable apart. A missing value is never shown as zero
- **Live data reports:** duration, lowest, highest and average of each value, missed answers, longest gap, lost connections, pauses by iOS and why it stopped. If the app cannot confirm that it is the same car after a lost connection, the values are kept apart
- **Connection history:** the last 200 connections with their end, with a filter and a text to share
- **Known adapters:** an adapter that worked before is recognized and shown at the top when you search. Give it your own name or let the app forget it. The app never connects by itself
- The history, reports, tests and adapters stay on this iPhone and are not in backups. **Erase all data** removes them. Shared reports have no car, license plate, vehicle identification number, mileage, own name or device number
- The test report now includes connection health, available values and the last live data report

## V1.4.8

- **Another currency:** choosing another currency only changed the symbol. The app now converts all amounts with the rate you enter: vehicle prices, inspections, defects, maintenance, refills, payments, parts, tools, projects, modifications and accidents, also in forms you did not finish. Totals, charts, reminders and widgets follow
- An example shows how the rate is read before anything changes. It is done in one step or not at all, and a safety backup is made first
- **Only change the symbol** is still possible, for amounts that were already in the new currency
- The app stays offline and does not look up rates. One rate is used for everything, also for older costs. Amounts in notes and saved PDFs do not change

## V1.4.7

### Live data (Beta)

- **Car battery:** engine speed and speed are now read every five seconds when the car gives them, also if you did not choose them. They are only used to see whether the car is in use, and are not shown or logged. Before, live data could go on for an hour with the engine off (#52)
- **Hybrid cars:** an unknown speed no longer counts as zero, so electric driving does not stop live data. If the speed stays unknown while the engine is off, live data stops after one hour (#52)
- **Limits:** looking for the adapter again now counts for the eight hours and for the hour without a known engine speed (#41, #42)
- **Disconnect:** also stops a connection that was still waiting to begin, and so does leaving the app (#53)
- **Another car:** if the control units give different identification numbers, the app compares them all instead of treating that as no number (#47)
- **Time in the background:** a late message from iOS about an old request no longer ends the new one, and a refused request leaves the old one running (#56)
- **Test report:** a short list of what happened during live data: background, lost connection, silent car, time from iOS and why it stopped (#50)

### Scanners

- A scanner that is closed right away no longer starts the camera afterwards (#54)
- **Flashlight:** no button if it is not certain which camera belongs to the scanner. When the scanner closes, the app checks the light itself and tries again if it stays on. A light that cannot be turned off is reported (#57)

### Erase all data

- Nothing is erased if the app cannot first save its list of what has to be cleaned up (#55)
- The app still knows that data was erased when that list could not be updated, also after a restart and with new data. A list that cannot be read is reported and never thrown away (#55)
- A file whose date cannot be read stays, and is reported as not cleaned up. This also goes for live data logs and widgets (#55)

### Known limits

- iOS decides how long an app may go on in the background. The texts in the app now say so

## V1.4.6

- **Flashlight:** turning on the light froze the camera in every scanner. The light now goes on through the same camera as the scanner. If the camera stops anyway, the light goes off and scanning starts again (#51)

## V1.4.5

- **Flashlight:** a button in the scanners for license plates, VINs and parts turns on a soft light. It goes off when you close the scanner. Taking photos and scanning documents already have the flash button of iOS

## V1.4.4

- **Scan VIN:** the camera button next to the VIN of a vehicle reads the number as text or as a barcode, for example behind the windshield, on the sticker in the door or on the registration document. You choose the right one. No photo is made or sent
- The letters I, O and Q are never in a VIN, so they are read as 1 and 0

## V1.4.3

### Live data (Beta)

- **A silent car no longer ends it:** when the car gave no values for about a second, for example when starting the engine, live data stopped for good. Now the app keeps trying for five minutes, says so, and goes on by itself (#50)
- **Lost connection in the background:** one waiting attempt lasts the whole five minutes, so iOS can wake the app as soon as the adapter is back. Before, iOS could pause the app between two attempts and nothing woke it again (#50)
- **Extra time:** while measuring in the background the app keeps asking iOS for extra time, so a short silence of the adapter does not pause it (#50)
- **Calmer in the background:** twice per second instead of ten times, which is easier on the battery
- **Live data log:** a new log can also start while the iPhone is locked
- **Test report:** says how often and how long iOS paused the app

### Known limits

- The demo still stops about half a minute after you leave the app, because it has no Bluetooth to keep the app awake. The live data screen now says so

## V1.4.2

Fixes for live data, widgets, erasing, the error log and SQL import. Your data, settings and backups keep working, and the database stays at version 16.

### Live data (Beta)

- **Car battery:** live data also stops after one hour if the car says it gives the engine speed but does not (#41)
- **Time limits:** a lost connection no longer starts the limits again. An engine that was off for nine minutes before the connection was lost, is not "just off" afterwards (#41)
- **Reconnecting** ends after five minutes, also while the app is still waiting for the adapter. A connection that comes just too late is closed (#42)
- **Live Activity:** if you remove it while the app is in the background, the app stops right away, also while reconnecting (#43)
- **One car at a time:** after a lost connection the app compares the vehicle identification number. If another car answers, live data stops. If the number cannot be read, live data goes on, but the lowest and highest values start again. The same happens if another control unit gives the value (#47)

### Widgets

- **Off stays off:** live values no longer come back on the widget after a lost connection, and the widget also checks the choice itself (#44)
- **Turning widgets or payments off** works, also if the data cannot be read or the file cannot be written at that moment. If something may still be shown, **Settings > Widgets** says so and the app tries again (#45)

### Data

- **Erase all data:** Try again removes only what was left. New live values and new lines in the error log stay (#46)
- **Error log:** a log that cannot be read for a moment, for example on a locked iPhone, is no longer overwritten. Old and new lines are joined later (#48)
- **SQL import:** a row with far too many values, or an unknown column, is refused as soon as it is found, before the rest is read (#49)

## V1.4.1

- **Reset to default:** one tap brings back engine RPM, vehicle speed, coolant temperature and oil temperature for the Live data widget, the Lock Screen and CarPlay
- **Settings > Widgets > Live values:** choose these values without an adapter connected

## V1.4

Live data keeps going, and the demo really drives. Your data, settings and backups keep working, and the database stays at version 16.

### Live data (Beta)

- **In the background:** **Lock Screen and CarPlay** is now on by default, so live data goes on when you lock the iPhone or open another app. If you turned it off yourself after turning it on, it stays off
- **On other screens:** live data no longer stops when you leave its screen. The Dashboard shows that it is running, with a Stop button
- **Reconnects by itself:** if the connection is lost, the app tries again for five minutes and goes on with the same values, also in the background. Only reading live values is repeated, never reading or clearing fault codes
- **Longer drives:** up to eight hours instead of one. It stops when the engine has been off for ten minutes, to spare the car battery. If the engine speed is not measured, one hour stays the limit
- **Gauges** for your chosen values at the top of the live data screen

### Simulated adapter

- **An invented drive:** accelerating, changing gear, braking, standing still and an engine that warms up. Engine speed, speed, temperatures, load, fuel and more change together, also on the Lock Screen, in CarPlay and on the Live data widget
- **Widget:** after you leave the app the Live data widget plays the invented drive for ten more minutes

### Known limits

- Swiping the app away stops live data. iOS does not allow an app to go on after that
- The demo has no Bluetooth to keep the app awake. After leaving the app, its Live Activity stops after about half a minute; the widget goes on. With a real adapter, Bluetooth keeps the app going
- Tested on Linux with a simulated adapter. Not yet tested with a real adapter, in CarPlay or in a car

## V1.3

More widgets, also for CarPlay. Your data, settings and backups keep working, and the database stays at version 16.

### Widgets

- **Live data** (small and medium): engine RPM, speed, coolant temperature and oil temperature. Small shows numbers, medium shows gauges. The widget shows the values you choose under **Live data > Values**, up to four
- **Live or not:** the widget says "Live" only while a reading is at most 20 seconds old. After that it shows when the values were read
- **At hand** (small and medium): tire pressure, oil and more from the specifications of the car you choose under **Settings > Widgets**
- **Quick buttons** (medium): a refill, maintenance, the pre-trip check and the OBD2 scanner with one tap

### CarPlay

- **Widgets in CarPlay** with iOS 26: Next up, One car, Live data and At hand. Add them on the iPhone under Settings > General > CarPlay > your car > Widgets
- **Live Activity:** larger numbers when one or two values are shown. If you have not chosen values yourself, it starts with engine RPM, speed, coolant and oil temperature

### Privacy

- The last live values and the specifications above are now also stored where the widgets can read them, on your iPhone only. Turning the widgets off or **Erase all data** removes them. License plates, vehicle identification numbers, amounts and notes are still never passed on

### Known limits

- iOS decides how often a widget updates. With the app open that is every few seconds; in the background about every two minutes at most, and iOS can make it less. The Live Activity shows new values up to once per second
- Oil temperature only shows if the car gives it
- Tested on Linux with a simulated adapter. The new widgets are not yet tested on an iPhone, in CarPlay or in a car

## V1.2

Widgets for the Home Screen and the Lock Screen. Your data, settings and backups keep working, and the database stays at version 16.

### Widgets

- **Next up** (small, and on the Lock Screen): the first thing that is due, for all your cars
- **Coming up** (medium and large): a list of all your cars with APK, maintenance, tire changes and payments
- **One car** (small and medium): what is due for the car you choose under **Settings > Widgets**
- **Counting down:** the days change every night, also while the app stays closed. A limit in distance uses the last mileage you entered
- **Tap a widget** to open that car, or the payment or the tires
- **Settings > Widgets:** turn them off, hide payments and choose the car

### Privacy

- Widgets show the names of your cars, what is due and when, also while the app is locked. License plates, vehicle identification numbers, amounts and notes are never passed on to them
- **Erase all data** also empties the widgets

## V1.1.2

A release with only fixes. Your data, settings and backups keep working, and the database stays at version 16.

### Privacy

- **Erase all data:** the erased text is also removed from the database file and the file next to it, while the app is open. If the database is busy, the app says so and you can try again ([#28](https://github.com/JeffBSystems/bosvoro-garage/issues/28))
- **Something left after erasing:** the app says so on every first screen and after a restart, until it is solved. **Try again** removes only the rest and keeps what you added in the meantime ([#16](https://github.com/JeffBSystems/bosvoro-garage/issues/16))
- **Notifications:** ones that were already shown are removed too when you erase everything ([#30](https://github.com/JeffBSystems/bosvoro-garage/issues/30))
- **Error log:** entries older than 90 days also leave the file ([#36](https://github.com/JeffBSystems/bosvoro-garage/issues/36)), and clearing can be tried again if it failed ([#26](https://github.com/JeffBSystems/bosvoro-garage/issues/26))

### OBD2 scanner (Beta)

- **Clearing fault codes:** nothing is cleared if a module answers for the first time during the last checks. The app reads the car again first ([#12](https://github.com/JeffBSystems/bosvoro-garage/issues/12))
- **Live data log:** if the file cannot be written, you see it right away instead of after stopping. Measuring goes on ([#37](https://github.com/JeffBSystems/bosvoro-garage/issues/37))

### Amounts

- **Typing another currency:** €12.50 in an app that uses dollars is refused instead of becoming $12.50 ([#31](https://github.com/JeffBSystems/bosvoro-garage/issues/31))
- **After a restore:** no amounts are shown until the currency of the backup is known, with a button to try again ([#32](https://github.com/JeffBSystems/bosvoro-garage/issues/32))

### Backups

- **Safety backups:** the latest three are kept in the order in which they were made, also after changing the clock ([#29](https://github.com/JeffBSystems/bosvoro-garage/issues/29))
- **SQL export:** a file that is too large to import again is no longer made. The app says so and advises a full backup ([#33](https://github.com/JeffBSystems/bosvoro-garage/issues/33))
- **Cancel:** also stops while the database or a chosen file is being copied ([#34](https://github.com/JeffBSystems/bosvoro-garage/issues/34))

### Messages

- **Problems in an open window:** the message appears right away in that window, once ([#35](https://github.com/JeffBSystems/bosvoro-garage/issues/35))

### Known limits

- Tested on Linux with a simulated adapter. Not yet tested with a real iPhone, adapter, CarPlay or car
- Erasing removes the data from the files of the app. What iOS keeps in the storage of the iPhone itself cannot be checked by an app

## V1.1.1

A release with only fixes. Your data, settings and older backups keep working. The database goes to version 16 by itself; a backup made with V1.1.1 cannot be opened in an older version.

### OBD2 scanner (Beta)

- **Clearing fault codes:** only possible after both the stored and the pending codes of every module were read. The app says what is missing ([#12](https://github.com/JeffBSystems/bosvoro-garage/issues/12))
- **Checked again just before clearing:** if the car then reports other codes than in the saved scan, nothing is cleared. You see the new scan, save it and choose again. You can stop during this check ([#19](https://github.com/JeffBSystems/bosvoro-garage/issues/19))
- **Freeze frame:** a value that one of the modules does not give is now shown as not read, instead of being left out quietly ([#21](https://github.com/JeffBSystems/bosvoro-garage/issues/21))
- **Bluetooth search:** every search starts with an empty list, so an unknown adapter also appears after a search in a busy place ([#15](https://github.com/JeffBSystems/bosvoro-garage/issues/15))
- **Live data logs:** the newest ten are kept in the order in which they were made, also after changing the clock or the time zone ([#22](https://github.com/JeffBSystems/bosvoro-garage/issues/22))
- **Scanner titles:** translated in all languages ([#24](https://github.com/JeffBSystems/bosvoro-garage/issues/24))

### Backups

- **SQL import:** an incomplete or damaged file is refused before anything changes. New exports end with a checksum; complete exports from older versions still work ([#11](https://github.com/JeffBSystems/bosvoro-garage/issues/11))
- **SQL export:** keeps every character, also unusual ones that were lost before ([#20](https://github.com/JeffBSystems/bosvoro-garage/issues/20))
- **Large SQL files:** read in small parts, so they need much less memory ([#10](https://github.com/JeffBSystems/bosvoro-garage/issues/10))
- **Cancel:** stops a backup, export or import within a moment and cleans up ([#17](https://github.com/JeffBSystems/bosvoro-garage/issues/17))

### Costs and stock

- **Recurring payments:** the day of the month stays the same when you edit one. A payment on the 31st is on the last day of a short month and on the 31st again after that ([#13](https://github.com/JeffBSystems/bosvoro-garage/issues/13))
- **Dates:** a day stays the same day in another time zone, for expenses, maintenance, parts, tools, projects and the inspection date. Records from before this version change only when you edit them ([#7](https://github.com/JeffBSystems/bosvoro-garage/issues/7), [#9](https://github.com/JeffBSystems/bosvoro-garage/issues/9))
- **RDW lookup:** the APK date stays right after changing the time zone ([#25](https://github.com/JeffBSystems/bosvoro-garage/issues/25))
- **Invoices:** a returned quantity, such as `-1 pc` or `-x2`, is never read as a purchase. It is under "Left out" with the reason ([#14](https://github.com/JeffBSystems/bosvoro-garage/issues/14))
- **Amounts:** a currency sign in the middle or twice, such as `1€2`, is a typing mistake and no longer an amount ([#23](https://github.com/JeffBSystems/bosvoro-garage/issues/23))
- **Whole numbers:** `12.5` or `-12000` is no longer changed into 125 or 12000. The field says what is possible and Save waits ([#18](https://github.com/JeffBSystems/bosvoro-garage/issues/18))

### Privacy

- **Erase all data:** also removes the live data logs, the error log and the choices for the Lock Screen, and says what could not be removed so you can try again ([#16](https://github.com/JeffBSystems/bosvoro-garage/issues/16), [#27](https://github.com/JeffBSystems/bosvoro-garage/issues/27))
- **Clear log:** says when the error log could not be deleted ([#26](https://github.com/JeffBSystems/bosvoro-garage/issues/26))

### Known limits

- Tested on Linux with a simulated adapter. Not yet tested with a real iPhone, adapter, CarPlay or car
- A recurring payment that had already moved to another day in an older version stays on that day; choose the first payment again to correct it

## V1.1

- **Live data on the Lock Screen and in CarPlay (Beta):** choose up to four values, such as engine speed and coolant temperature. They stay visible as a Live Activity while the iPhone is locked, and iOS 26 also shows it on the CarPlay Dashboard. Off by default, under Live data. Not yet proven with a real iPhone, adapter and car

## V1.0.3

- **Terms of use and privacy policy:** the same look as the changelog, also when you first open the app

## V1.0.2

- **Terms of use:** shown when you first open the app, in your own language. You can continue after accepting them ([text](TERMS.md))
- **OBD2 scanner (Beta):** off by default. Turn it on under Settings, after accepting each condition. Turn it off again at any time
- **Privacy policy:** in the app under Settings ([text](PRIVACY.md))

## V1.0.1

### Workshop and invoices

- **Unit of a part:** cannot change any more once there is stock, a reservation or history, so 5 L never turns into 5 ml ([#1](https://github.com/JeffBSystems/bosvoro-garage/issues/1))
- **Invoices:** a minus sign apart from the amount, such as `- 7,49`, is never read as a purchase. The line is under "Left out", with the reason ([#3](https://github.com/JeffBSystems/bosvoro-garage/issues/3))

### Amounts and dates

- **Amounts:** a point, comma, space or other sign per thousand in the wrong place is refused, also in Arabic digits. `12.50,00` is no longer read as 1250 ([#2](https://github.com/JeffBSystems/bosvoro-garage/issues/2))
- **Recurring payments** keep their day in every time zone, with reminders, when editing and after a restore ([#7](https://github.com/JeffBSystems/bosvoro-garage/issues/7))

### OBD2 (Beta)

- **Freeze frame:** a module with a fault code that does not answer is named, and the scan is then incomplete ([#4](https://github.com/JeffBSystems/bosvoro-garage/issues/4))
- **Original scan:** kept apart from what you edit, and shown with the session. Clearing is only possible when the original is unchanged and the saved codes still have their own module, status and freeze frame ([#5](https://github.com/JeffBSystems/bosvoro-garage/issues/5))
- **Live data logs:** two logs in the same second no longer overwrite each other ([#8](https://github.com/JeffBSystems/bosvoro-garage/issues/8))

### Backup

- **Restore:** a damaged or fake ZIP is refused before it can fill the memory ([#6](https://github.com/JeffBSystems/bosvoro-garage/issues/6))

## V1.0

Everything that was numbered V3.0 to V4.0.4 before is now V1.0. OBD2 with an adapter is in beta: it was tested with a simulated car, **not with a real adapter or car**. Not every screen has been checked on an iPhone; see [Testing](Documentation/Testing.md).

### Name and design

- **Bosvoro Garage**, a Bosvoro Automotive product, made by JeffB Systems, with its own logo, icon and colors
- **Links at the bottom:** tap JeffB Systems for GitHub or Bosvoro Automotive for the website
- New pages for the changelog and the licenses

### Languages, countries and units

- **Seven languages:** English, Dutch, German, Arabic (right to left), French, Polish and Russian, for the screens, messages, notifications, inspection and every PDF. What you type yourself is never translated
- **Units:** metric, UK or US, chosen by country and free to change. Stored values do not change
- **Currency** by country, also currencies without cents. Existing amounts are never converted
- **Name of the technical inspection** per country, such as APK, MOT or HU. License plate lookup only in the Netherlands
- Numbers with a point, comma, space or apostrophe are read the same way everywhere, also in other scripts and calendars. A space in the wrong place is refused

### OBD2 (Beta)

- **Bluetooth LE adapters** of the ELM327 type: stored, pending and permanent fault codes, freeze frame, readiness monitors and the vehicle identification number, with or without a vehicle in the app
- **Live data** with the lowest and highest value, the module and the rate, saved in a log on the iPhone
- **Clearing** only after saving and a confirmation, with the engine off and the car standing still. The saved scan must have every code of every module. The command is sent once and never repeated, and the app reads again afterwards
- **Clear about what is missing:** an answer that is late, damaged or refused is never shown as "no fault codes", and an incomplete scan stays marked as incomplete
- **Comparing two scans** by code and module
- Another car, an unknown engine state or a scan that was not saved stops the app before anything is sent
- Simulated adapter and a test report without personal details
- There is no command for programming, coding or controlling parts of the car

### Vehicles

- **Specifications:** oil, other fluids, tire pressure, torques, spark plugs and battery
- **Tires:** sets with tread depth, age, kilometers, storage place and history
- **Mileage history:** every reading in one list with a chart, averages, warnings and corrections
- **Accidents and modifications** with costs, photos, documents and a PDF
- **Labels**, for example for a car of a family member, and scanning a license plate with the camera
- **Archive:** archiving stops the recurring expenses of a vehicle and keeps what was paid
- **Timeline** with everything that happened to a car and the total costs

### Workshop

- **Parts:** stock, reservations, minimum, value and history. Parts used in maintenance are taken from stock once
- **Scan parts:** barcode, article number and brand from a box. The app never mixes two boxes
- **Autodoc:** search a part and keep its Autodoc number. It is the only shop that works with the inventory for now
- **Parts from an invoice**, a first version: you check every line. Repeated invoices, returns, other currencies and prices that are not clear are reported
- **Tools:** status, lending, inspections, calibration and value
- **Procedures** with steps, photos and revisions, and **repair projects** with tasks, parts, budget and photos
- **My services:** fill in a service with one tap
- **Pre-trip checks:** quick, standard, long journey or your own

### Costs, reports and reminders

- **Fuel and expenses:** consumption, recurring and upcoming payments, cost per kilometer and an estimate per year. Every cost counts once
- **Sales dossier** for a buyer, and PDF files of parts, tools, costs, mileage and more
- **Notifications** for payments, tires, tools, stock, warranty, projects and checks, each with its own switch. A reminder moves along with the date of the next service
- **Dashboard** with projects, payments, stock, tools and recent activity

### Data and errors

- **Clear errors:** what went wrong, whether your data was saved and what you can do. The error log stays on the iPhone and holds no personal details
- **Safer backup and restore,** also when storage is full or files are missing. Large tasks can be cancelled
- A failed read is never shown as zero costs or an empty list
- **Erase all data** also disconnects the adapter and removes temporary files
- **Database schema 14.** Backups made since V0.1.0 can be restored; a backup from this version cannot be restored in an older one
- The findings of six audits are fixed; see [Audits](Documentation/Audits/README.md)

## V0.2.0

### Added

- **AutoScout24:** paste a listing link when adding a vehicle; the app fills in the details, the seller's text and up to 10 photos
- **RDW licence plate lookup:** enter a Dutch plate for a new or saved vehicle; the app fills in brand, model, year of first registration, fuel, power, engine size and APK date. It warns about an illogical odometer, open recall, expired APK, export or taxi
- **Plate from AutoScout24:** when a listing from the Netherlands shows the plate, the app looks it up at the RDW right away
- **Maintenance PDF:** all maintenance of a vehicle, or the jobs you choose, to show a buyer: who did it, date, mileage, parts, photos and the last time per component. You choose whether costs, notes, plate and VIN are included; the app points out missing or decreasing mileage first
- **Several jobs in one service:** tick everything that was done, with "Small service" and "Large service" as a quick start and a field for other work. The title is filled in if you leave it empty. Database schema 2; existing records are kept
- **Receipts and invoices:** keep PDFs with a vehicle, defect or maintenance record, chosen from Files or scanned with the camera. They are included in full backups and can be added to the maintenance PDF
- **APK reminder:** for purchased vehicles, 2 weeks, 1 month or 2 months ahead plus a last one a week before; an APK that expires within 60 days is on the dashboard
- **New vehicle:** photos can be added before the first save
- **Example photos:** 145 photos of car parts with 180 checks, also in existing inspections and without internet. Tap a photo to view it full screen and zoom
- **Photo credits:** maker and licence below each photo and under Settings > Example photos
- **Animations:** smoother expanding, status buttons, counters and progress bars; toned down when Reduce Motion is on

### Changed after the source audit

AutoScout24 import:

- **Limits:** a page can be at most 5 MB and a photo 8 MB, counted after unpacking; at most three photos are downloaded and processed at once
- **Addresses:** only HTTPS to AutoScout24 is allowed, and every redirect is checked before the app connects to it
- **Confirmation:** the app lists the fields that would change and asks first; you can also fill only the empty fields
- **Other car:** after you confirm, all details and photos of the previous car are removed, including your own photos. Your own photos count as input, so the app asks first
- **Price:** only taken over when the page shows that it is in euros
- **Production year:** only filled in when the listing gives it; the first registration goes in the notes
- **Turbo:** only set for engine names that always mean a turbo; no longer for PureTech or TGI, 3.0 TFSI or the word "turbo" alone
- **Changed pages:** unknown or damaged page data gives a clear message; a second place in the page is tried first
- **Stop button**, and closing the editor stops the download

Rest of the app:

- **Drafts:** "Start over" also removes new photos, and the app warns when a draft cannot be stored
- **Photos:** a failed save also removes photo files that were already written; images with extreme dimensions are refused
- **PDF:** the file name limit now counts bytes, because one visible character can take up many
- **Damaged database:** if moving the files back also fails, the app says where they are; two attempts never share a folder
- **Reminders:** completed tasks no longer take up one of the 60 places, a reminder later in the current minute still fires, valid reminders stay in place during an update, and permission given in Settings is picked up
- **Backups:** two safety backups in the same second no longer replace each other, and an existing file stays until the new one is ready
- **File window:** cancelling is no longer shown as an error

### Fixed

First called V0.1.1.

- **Dashboard:** the "Add vehicle" button on the empty dashboard was stretched and had no text
- **Dashboard:** quick actions keep their normal size and always show icon and text
- **OBD2:** if live data cannot be read, the app shows an error instead of an empty session that would erase the data when saved
- **Double tap:** tapping Save or Start twice no longer stores photos or inspections twice
- **Start:** if iOS loads the app while the iPhone is locked, the database is opened again as soon as the app becomes active
- **Reminders:** shown while the app is open, no longer restored by an older update running at the same time, and a refusal by iOS is reported
- **Errors:** clear Dutch messages for full storage, an unreadable database and deleted vehicles; photo loading errors are shown
- **Damaged database:** also offered when single records are unreadable; if setting files aside fails, everything is moved back
- **Import:** refuses values that are valid but written differently from what the app stores, such as lowercase IDs
- **PDF:** a very long vehicle name no longer prevents the report from being created

## V0.1.0

First version. Builds and starts on an iPhone, but most functions are not yet tested there; see [Testing](Documentation/Testing.md).

### Added

- Dashboard, Vehicles, Inspections, Maintenance and Settings tabs, with a Dutch interface and English component names
- Vehicle records with photos, archive, search, filters, sorting and side-by-side comparison
- Used-car inspection with 24 sections and 320 checklist items (template version 1), saved to SQLite on every tap
- Measurements with assessment, DOT tyre dates, red flags, repair cost estimates and a purchase decision
- Defect registration, linked to inspection items without duplicates
- Manually entered OBD2 sessions: trouble codes, live data, readiness monitors and before/after comparison
- Maintenance history, planning by date and mileage, intervals and local reminders
- Local photos with captions; location metadata is removed
- PDF reports: full, defects only and purchase summary
- SQL export and validated SQL import; full backup and restore including photos
- Optional Face ID lock with device passcode fallback
- Removable demo data

### Fixed during the source audit (before release)

- **Restore:** existing photos are never overwritten. A photo with the same name but other contents gets a new name, so a failure or a killed app leaves the old data complete
- **Restore and import:** the file list must match the manifest exactly, photos are compared by SHA-256, impossible numbers and dates are refused, and hidden schema objects and overlapping ZIP entries are detected
- **Backup:** checksums and writing the ZIP no longer block the interface
- **Damaged database:** the app can set it aside and start empty, so that a backup can be restored
- **Lock:** only successful authentication unlocks the app. Data is now also covered when the app switcher opens
- **DOT code:** week 53 is accepted in years that have one in the US or the ISO week numbering, and refused in other years
- **Critical findings:** a defect that was raised to critical is no longer hidden behind a Fail item that is not critical itself
- **Drafts:** a restored draft only applies the fields you changed, so it cannot overwrite newer data
- **Input:** an editor with an invalid amount cannot be saved; implausible measurements are flagged instead of rated good
- **Percentages:** no longer 1% too low through floating-point rounding
- **Maintenance:** the suggested next service follows a changed date or mileage
- **Photos and PDF:** lower memory use when importing, viewing and creating reports
- **Privacy:** temporary exports, PDFs and import copies are removed at the next start
- **Template:** corrected the Dutch ownership transfer and insurance instructions, tyre, oil level, temperature and idle guidance, and one red flag name
