# Changelog

## [Unreleased]

### Changed
- Smart Key, Benutzerverwaltung: columns Benutzer, Beschriftung, Zugang, Bearbeiten, Entfernen.
- Tables: the column of the ticks to remove entries is called Entfernen (was Auswahl).
- Router testen: second card Router warten with Diagnose-Log, Weiterleitungstabelle (read, initialise) and Neustart; log and forwarding table left the system settings. Communication legend in three columns on the PC.
- Einrichten and Diagnose: a picture tile per sub page, its description below.
- The old PDF handbooks (documentation.pdf, setup.pdf, ha_basics.pdf) are gone; the handbook in the app replaces them.
- System documentation (Dokumentation erzeugen) in the Habitron look: title band, one card per part, tables as in the app; prints one part per page.
- Start page: tiles to Hub, Router, Module and Dokumentation above the support card; on the PC without the Hub tile.
- Start page: tiles Einrichten, Einstellungen and Diagnose for those who have these pages in the menu.
- Handbook: the chapters Inbetriebnahme, Einrichten, Systemeinstellungen and Diagnose only in installer mode; the Einrichtung guide too.
- Handbook: pictures outside the installer chapters show the menu without Einrichten, Einstellungen and Diagnose.
- Dialog Systemkonfiguration is called "Systemkonfiguration und Backup"; its part "Konfiguration sichern (Backup)".
- Modul anlegen: the module type part of the serial number stands fixed in front of the field; only the rest is typed.
- Tables sort with the library (tablesort gone): license lists and event log dates now sort too, Module verwalten sorts by the entered address.
- Documentation rewritten as one handbook in the common Habitron look, with current pictures, path, search, contents and glossary; the help (?, F1) opens at the section of the page, the step or the dialog.
- Configurator in the common Habitron look (Habitron UI 0.52.1): cards, picture tiles, dialogs; also on phones.
- Start, documentation, licence and message pages in the common look; the log file button sits in the action bar.
- System settings: fields, states and buttons of one width in columns.
- Hub, router, module and setup pages: the photo stands in the page head, the cards use the full width.
- Module table: "Übernehmen" is active only after a change.
- Settings: "Speichern" is active only after a change; a click on a step chip jumps to that step and keeps the entries.
- Updates dialog: the firmware choice stays visible, disabled when up to date; on phones the file name fits, "Laden" below it.
- Automations: a click on a row selects it, the selected row is marked; step chips open their page; "Speichern" and "Übernehmen" are active only after a change.
- Page head: the photo stands at the right edge, larger.
- Action bar: all buttons in the same font.
- Paging through the pages at the page edge (wheel, swipe, arrow keys) as in all Habitron apps; step pages do not page.
- Side menu in install mode: the habitron logo stands at the foot of the menu again.
- Smart Key protocol: "Protokoll löschen" asks first; dates stay on one line.
- Module test, forward table and router log show the side menu; during a module test it is locked until "Modultest beenden".
- Communication test: legend of the column abbreviations under the table.
- BT bridges: status as a list, settings as form rows; also on phones.
- New and edited automations: trigger, condition and action as form rows; full width on phones, no scroll bar in the card.
- Forward table and router log: router photo in the page head.
- Communication test: table, legend and button keep their distance.
- BT bridges: the password eye of the common Habitron look.
- Tables in the Habitron look: module test, communication test, forward table, Smart Key log, licences.
- Questions before deleting or resetting.
- Firmware update: modules chosen as tiles; the page is locked while the update runs.
- "?" opens the matching chapter of the documentation beside the page.
- Updates dialog: one line each for router and modules, firmware choice and "Laden"; an own file is chosen in the same list.
- Restoring a configuration: one line with the local backups and "Eigene Datei …", then "Laden"; also for modules and in the setup.
- Action bar: "Konfigurationsdatei" is now "Sicherung"; on phones a long button label gets a smaller font instead of being cut.
- File dialogs without a list (no local backups, everything up to date, setup) show a field that opens the file choice instead of an almost empty list.
- Module settings, counters: number field and buttons have the same height.
- Automations: a double click (double tap) on a rule opens it for editing.
- Table headers dark with white text, also the repeated module headers of the external automations.
- Sortable columns show one small triangle beside the label (no second mark).
- Automations: arrow keys move through the rules, Enter opens the chosen one.
- Automation editor: trigger, condition and action each in a box of their own; on phones the label stands above the fields, with equal room left and right.
- Hub page: Software, Hardware and Netzwerk each in a card of their own, as on the router page.
- Fields as slim as buttons; anlegen and entfernen equally wide beside a number field; brightness unit lx beside its field; ticks and radios as close to their text as elsewhere.
- Kommunikation testen: abbreviations folded under the table; Neu laden in the action bar.
- Automation lists: short conditions stay on one line, columns as in the other tables; the step chip „Lokal“ no longer shows the firmware tooltip.
- Buttons in warm grey instead of red; the main button dark grey.
- Keyboard focus on a button shows as a short bar below its label; a dialog marks the button it opens on.
- Settings: Enter in a field no longer jumps to another step; in the Nr field it presses "anlegen".
- Labels of keys, LEDs, direct commands and messages on the Smart Controller Touch: one field of 32 characters (two lines only on Smart Controller XL and Mini).
- Abbruch asks "Änderungen verwerfen?" while something is changed (also on an earlier step); "Zurück" keeps the changes. No message after.
- Lists with an add row (e.g. flags): gap between the table and the row below it.
- Times in tables (e.g. roller shutter travel time): narrower field, the unit beside it.
- Automations: the delete dialog names the chosen rule again and also opens for the last rule; "Neu" for external rules takes the chosen one as template.

### Fixed
- After an update a page could meet the old style sheet from the browser's cache (start page tiles without style); style and scripts are now checked on every load.
- System documentation: file store in GB with the right share in use; "Seriennr." spelt right.
- Tables: a column that does not sort shows no sort arrow; the pick-all tick sits above the ticks below it.
- Automation lists: a sorted list keeps every rule under its own module; before, a rule could move under another module and open with a different triggering module.
- Firmware update shows its progress again.
- Router page opens again with an unknown router mode.
- Smart Configurator for Windows: router and module pages open again.
- Module settings keep the name of the night light.
- Module settings: a second click on a step chip no longer ends in an error.
- Buttons of the action bar centred under the cards on hub, router and module pages.
- Automation editor: a new rule can be taken over unchanged, e.g. a copy onto another module.
- Automation editor: Enter in a field takes the rule over instead of cancelling it.
- New external rule: "Weiter" only with a module chosen; before, it deleted the selected rule.
- Smart Configurator on the PC: "Updates" on the start page opens its dialog again.
- Smart Key: the step Fingerabdrücke only with users; before, it ended in an error.
- Smart Key: a removed or newly taught fingerprint can be saved.
- Smart Key: the event log page shows the menu.
- Smart Key: the event log shows all entries, not only the first 16.
- Smart Key: Protokoll sichern no longer ends in a server error; an entry with an invalid time stamp reads "ungültig".
- Smart Key: teaching a finger no longer asks to discard changes and no longer locks the page.
- Smart Sensor: as outdoor sensor the temperature control row is hidden again; saving shows its progress.
- Messages: a new message is no longer proposed with a reserved number 51–100.
- Counters and logic functions: Enter in the dialog creates the entry instead of an error page.
- Swiping and arrow keys keep working after keeping changes in the "Änderungen verwerfen?" question.
- Forwarding table: initialising is protected against a repeated request.

## [3.7.1] — 2026-12-08

### Changed
- SC Touch app 1.5.10:
  - Voice commands from a distance are recorded completely.
  - Announcements no longer trigger the wake word.
  - Wake word recordings can be sent to Home Assistant (off by default, requires integration 3.4.10).
- Setup and diagnosis pages only for the installer.
- Ready for Home Assistant 2026.12.

## [3.7.0] — 2026-12-07

### Changed
- SC Touch app 1.5.4 (requires Habitron integration 3.4.9):
  - Announcements play reliably.
  - Wake word selectable in Home Assistant.
  - Voice start waits for running announcements.
  - "Sign in" button in the settings.

### Fixed
- Reading module faults no longer interrupts operation.
- Outdated module faults are cleared.

## [3.6.9] — 2026-12-05

### Fixed
- The module status for Home Assistant states its real block length; with exactly 23 or 46 modules the integration refused to set up with "incomplete module inventory".

## [3.6.8] — 2026-12-05

### Added
- System settings: "Kopplung mit Home Assistant" shows whether the hub is paired and resets the pairing.

### Fixed
- The module status leaves out a module the router lists but the hub has not read in, instead of a lone length byte. (This did not fix the "incomplete module inventory" error, see the next version.)
- System settings: the "Zurücksetzen" button of "Kopplung mit Home Assistant" has the size of the other buttons.

### Security
- The debug log no longer contains the Home Assistant token sent by the integration; long command data and responses are shortened there.
- As a Home Assistant app the hub signs in to Home Assistant only with the app's own access and no longer accepts or keeps a token sent over the network; a token stored by an earlier version is deleted.
- As a Home Assistant app the hub accepts connections to its interface for Home Assistant only from its own machine; other devices in the network are refused.
- As a Home Assistant app the hub pairs with the Habitron integration on its own and from then on accepts only signed commands; an older integration keeps working until then and Home Assistant shows a notice to update it.

### Removed
- Forwarding of commands between hubs over the network.

## [3.6.7] — 2026-11-27

### Fixed
- As a Home Assistant app the hub provides the SC Touch app for the panels at every hub of that Home Assistant, also without a panel at itself.

## [3.6.6] — 2026-11-26

### Added
- System settings: "Speicheradresse von Modul auslesen" opens a popup that reads 24 bytes at a time from a module's RAM, XRAM, external memory or EEPROM; each reading adds one line with address and values to a log that can be copied or downloaded.

### Changed
- Bundled SC Touch app 1.4.8 (replaces 1.3.1): new wake words with less CPU load, automatic button backlight, one update dialog for app and module firmware, and display and LED brightness follow the room light again.

### Fixed
- As a Home Assistant app the hub asks the Supervisor for its app name again when it did not answer at start; before, the SC Touch app update stayed in the wrong folder until a restart.

## [3.6.5] — 2026-11-24

### Added
- BT bridges are found on the network and shown on their own page below the router, with their clients, firmware and radio link; settings behind the page's settings button.
- BT bridge firmware is updated from the hub like module firmware: "BT-Bridge" appears in the update list when a master or client is older than the file, master first, then each chosen client over its own WLAN or, failing that, over the radio link. The commands go through the router; the bridge's web interface is only read.
- While a BT bridge is updated, the modules behind it are not reported to Home Assistant as faulty and show "Update" in the communication table; their error counters are reset afterwards.
- The "BT-Bridges" menu entry and page stay as long as a bridge is registered (a module flagged as wireless, or a master found in the network); without a confirmed master the page names what is known and points to the set-up row.
- A BT bridge master is asked over the router through the wireless addresses the router reports, also when mDNS finds nothing: the log says whether it is in the WLAN, and a master that answers is taken over by its address.
- BT-Bridges settings: without a master in the WLAN the WLAN name and password can still be sent by cable to the master in front of a module address (unverified by the master).
- System settings: "BT-Bridge ins WLAN bringen" opens the set-up hotspot of a bridge that is not in the WLAN yet, by cable through one of its modules, and shows the one-time password.
- The system backup keeps one line per BT bridge master, between the router and the modules; a restore enters the bridges again.
- Under settings, all BT bridge masters can be given new WLAN credentials at once through the router, or open its set-up hotspot with a one-time password, shown as a QR code a phone can join for a master that has lost its WLAN.
- The hub asks the BT bridge masters for their status through the router every minute in normal operation, so the page shows a master that has lost its WLAN and whether its hotspot is still open.
- Each BT bridge client on the bridges page has a button that checks it through the router and reads its BT reserve again.
- BT bridge masters are read over WLAN only every 10 minutes and when their page opens; their counters come through the router, shown per client and resettable under settings.
- With BT bridge 1.2.14 the status through the router also carries the BT reserve, the WLAN level and stale WLAN data, so the page and the update offer stay current between the web reads.
- BT bridge firmware 1.2.14 is shipped.
- The BT bridge status is read through the router once a minute in a short, silent server-mode turn, since the router passes module answers on only there; the page shows the current state. Counters show per client as shares of its requests.
- A BT bridge image can be uploaded in the browser for one update; it is removed afterwards, and only the shipped files are offered.

### Changed
- A failed module update logs where the router gave up (its ISP state: level, retries, errors, bytes sent).
- "Modul aus dem Update-Modus holen" (system settings) restarts any module address, also one missing from the read-in, and shows whether the module confirmed it.
- A BT bridge found in the network is shown only once a module of this router reports it, so a second hub in the same network no longer picks up another hub's bridge.
- A BT bridge client that gives no status (bridge switched off or removed) is asked every 10 minutes instead of every minute.
- During a BT bridge update Home Assistant keeps working: the router is held only for the few short commands, not for the whole update.
- A lost switch to server mode is sent again; BT bridge queries are skipped without confirmed server mode instead of waiting 10 s, bridge commands switch silently, and counter resets log at debug.
- BT bridge firmware 1.3.0 is shipped.
- The BT bridge refresh button asks status and counters in one silent server-mode switch.
- BT bridge page: per client a "Kommunikation" row (slow, retried, unanswered in %) without the request count; first router status only in the debug log.
- Switching the router to server mode waits only until the router reports it, instead of a fixed second.
- BT bridge masters are found by mDNS only and need no file of their own; the entry by IP address is gone.

### Fixed
- Temperature limits of an automation trigger can only be set from 0 to 60 degrees: a negative limit was stored as a value above 60, which every module compares as a positive temperature, so the automation never triggered. Existing automations with a negative limit have to be saved again.
- The debug log no longer shows the WLAN password or the hotspot password sent to a BT bridge; they appear as '*'.
- A module that still sits in its boot loader after a firmware update (version request answered with FF 02) gets its channel power pulsed once, which starts the new firmware; the outcome is logged.
- The module update page shows "Abschluss..." instead of "Update: OK" until the router has reported the result of a module.
- A module that does not answer at start is logged as "not responding" and left out, instead of being read in with an empty automation list.
- Automation descriptions are right for local flag 8, SC Mini inputs, shutter position from transfer and the 8th logic input; unknown automation lines are kept on save.
- Module list read-in, dimming of unknown modules, offline cover positions, the license page and a stuck router during module flashing are handled correctly.
- BT bridges: commands go through a connected client, counters are reset only after a real update attempt, odd values from the bridge no longer break the pages.
- Configuration pages: adding a module waits for running bus commands, settings forms change only their own fields, restore opens only offered backups.
- Changing a module address keeps reserved addresses without a module intact.
- If switching to server mode for a BT bridge query fails, the hub returns to operate mode.
- Opening and cancelling the automation dialog no longer changes the rule, and rules triggered by mode or collective commands or forwarded from another router open without an error.
- A corrupted router frame or a lost mode answer no longer stalls the event server or a configuration command.
- Names with quotes or angle brackets are shown and saved correctly on the settings pages instead of being cut off.
- A module list upload survives a lost answer, gives up instead of running forever on a module that never acknowledges, and is repeated next time after a refused package.
- Air sensor calibration, baud rate change, forward table and router test pages release the router if a router answer is lost, instead of cutting off Home Assistant until a restart.
- Automations step 3: deleting or changing a forward acts on the forward chosen, not on an external trigger.
- Saving settings or automations is refused if another module was opened meanwhile, instead of writing into that module.
- A module whose setup failed no longer stops the event server; SC XL-1 and FanMatrix are no longer dropped at start.
- A failed start closes the serial port before retrying, and after three failed starts the hub starts without reading the system.
- Setpoint 2 of Smart Controllers is uploaded from the right bytes instead of an absurd value.
- Automations triggered by a mode or collective command are no longer duplicated in the target module on each save.
- An unknown network command no longer repeats the previous command.
- The configuration pages serve no files outside their folders, accept the HA user header only from the HA network, refuse actions triggered by foreign web pages, and answer each network client on its own connection.

## [3.6.4] — 2026-09-21

### Fixed
- A router answer that never arrived, arrived corrupted, or belonged to a different command is now named in the log instead of being processed as if it were data - until now the hub could work with invented values and say nothing. Everything else behaves exactly as before.
- A command the router rejects is logged with the reason it gave.
- A failed command no longer leaves the hub blocked: Home Assistant keeps working instead of losing every entity until a restart.
- A failed router firmware update releases the network block again and puts the serial port back to its normal speed.
- An interrupted start-up no longer leaves the router in server mode, where it runs no module-to-module automation.
- The boot wait after a router restart no longer ends in an error when the router does not answer at once, and a failed firmware transfer can report itself again.
- A start-up that is interrupted no longer leaves the hub waiting forever: until now Home Assistant could hang on the hub without any message.
- Reading the system or a group mode no longer sends the same command over and over when the router answers something else; it now gives up after a few tries and says so.
- A firmware update that cannot reach the serial port now restarts the router instead of leaving it in programming mode, where it does nothing at all.
- A page that works longer than a minute is no longer carried out several times: Home Assistant re-sends the request after 60 seconds, which used to run a full system read-in five times over from a single click. Every form now carries a one-time token, so a repeat is recognised as the same submission and is answered with the first one's result - the page you expect still appears.
- A module firmware update answered with an error page: the one-time token of the form was read as a module number. Nothing is carried into a form's own fields any more.
- The "Neustart" button on the module table opens the wait popup again, instead of looking like a dead button while it read the whole system in.
- Adding a module by its type works again.
- Pages that read their arguments from the address no longer see the one-time token in front of them, which left the settings and step pages without an answer.

- The log speaks English again at every level: module faults and the new-firmware notice are put into words where they are shown, so the interface stays German.
- Messages about sending, about a refused restore and about a failed file copy are English in the log.
### Changed
- A page is no longer kept by the browser, so going back and pressing the same button acts again instead of answering from the first result.
- The message after a configuration upload is German, like the page it appears on.
- A popup stays centred on the screen, but on a window wider than the page it goes no further right than the middle of the header and footer, instead of sitting off to the side.
- The configuration file popup keeps its size: aligning the "Nur Änderungen" box no longer stretches it across the screen.
- The wait popup during a router restart now names the module being read in and lists the result per module, instead of showing a moving bar under an unchanged title.
- The wait popup opens empty instead of showing the result lines of whatever ran before it.
- A re-initialisation that fails now says so on the page instead of answering with a bare error, which used to leave the installation without a single module until the hub was restarted.
- Automations belonging to a serial number that no module carries are reported instead of being dropped in silence.
- A transfer that was aborted no longer ends on a full progress bar.
- A module that cannot be read in is reported the same way every time, and the message says it is no longer reachable rather than claiming it was removed from the installation.
- A file transfer from the configurator no longer shows the progress of whatever the web pages did last.
- A serial port that will not open reports a new reason when the reason changes, instead of staying with the first one.
- Uploading a configuration leaves the wait popup empty again, so the next one does not open on the last upload's progress.
- The hourglass in the wait popup is the deep red of the rest of the interface instead of a bright signal red.
- Module faults are named in German, like the rest of the interface.
- The wait popup says when an operation has stopped reporting instead of standing still without a word. It measures that from the last change rather than from the start, so an operation that keeps moving is never cut off - and it waits a minute on a bar that has stopped, five on the hourglass alone, which has nothing it could move.
- A router restart shows its bar from the first moment instead of spending its first seconds on the hourglass.
- Restoring a configuration or a backup shows the same progress as everything else - a bar, the module it is working on and a line per module - instead of an hourglass that said nothing while the server was already reporting all of it.
- Uploading a configuration no longer switches the router back to operate mode halfway through, which let the event server read the same port the upload was still writing to.
- Transferring the module table asks who is asking, like every page around it.
- A module that could not be read in now says why, and says that it was removed from the installation, instead of claiming it had been skipped.
- The wait popup can clear its result list again, so lines from an earlier step no longer stay on screen for the rest of the run.
- Pressing a button twice in quick succession acts twice, as it did before: only a repeat that arrives a minute later - which is Home Assistant retrying, not you - is folded into the first.
- The progress bar matches the module count it shows: a re-initialisation stood at 70 % while reading module 11 of 24, because it used the scale of the router restart, where the first half is the router booting.
- The log shown in Home Assistant now holds normal progress and real faults only. Retries that then worked, fallbacks that held, discarded leftovers and drained buffers moved to the detailed log file - and where such a fallback does not hold, the log says so.
- A fallback that keeps holding is now reported once, and again when it is over: a router that stops delivering its module list or its channel status used to serve the values from before in complete silence, which made a module added or removed go unnoticed.
- An aborted address transfer says in the log which module refused and why; until now that existed only in the popup, which is gone the moment the transfer ends.
- A bus that stays at half speed because the switch to 38400 failed is reported again, and so is the reason a serial port could not be opened.
- A module firmware update after a router update reports its progress again instead of running silently to the end.
- A module firmware update writes one progress line per percent instead of one per package, which was up to 255 lines per module.
- Waiting for the router to boot, or for the serial port, is now said once instead of once per second.
- A router that cold-started has its module mirror rebuilt again before the modules are read: making the boot message appear once had erased the very note that the boot had happened, which could leave modules missing after a restart.
- The Home Assistant token and the SIM pin no longer appear in the log.
- The "Neustart" button on the module table now shows the wait popup as well: it reads the whole system in again, which takes about a minute and gave no feedback at all until now.

### Removed
- A network-block release flag that was never set, and the middleware that read it.

## [3.6.3] — 2026-09-18

### Changed
- After a firmware update the module is asked for its version directly instead of waiting 15 seconds for the router to refresh its copy; the version is logged as the module sends it, once for all modules that report the same one.
- A finished module update now says how it ended ("finished: OK", "failed", "skipped") instead of only that it finished.

## [3.6.2] — 2026-09-18

### Fixed
- After a module firmware update the hub re-reads only the module's version instead of its whole configuration list, which the module often cannot deliver right after its restart, and asks again if it does not answer at once.
- A module type with several matching firmware files is offered the newest one instead of the file read last.

### Changed
- The log now names the version a module reports next to the version of the firmware file, so an update that keeps being offered can be traced.

## [3.6.1] — 2026-09-17

### Fixed
- After a module firmware update the hub page no longer keeps offering the update for that module type, and Home Assistant receives the version the module actually runs.
- A module firmware update started from Home Assistant no longer leaves the hub blocked if the flash fails.

## [3.6.0] — 2026-09-17

### Changed
- The changelog in Home Assistant's update dialog no longer starts with the repository introduction (whose link led nowhere) or an empty "Unreleased" section.
- Bundled firmware updated: modules can be learned by button again and are reachable by the serial broadcast in factory state (all module types), SC Touch app 1.3.1.

## [3.5.11] — 2026-09-16

### Fixed
- A firmware update started from the web page no longer repeats itself: reloading the page after a flash used to send the update again and flash the router or the modules once more.
- The hub page no longer shows another app's name as the Smart Center's name (e.g. "core-samba.local.hass.io"): as an app the name now comes from the Home Assistant host.

## [3.5.10] — 2026-09-15

### Fixed
- A reserved address without a module no longer shifts every module above it: module lookup goes by address, so the config pages name the right module and module status and forward-table healing reach the right one.
- A re-initialisation that fails part way no longer leaves the router in server mode (where it runs no module-to-module automation) until the hub is restarted, and a router kept there for lack of a client connection is now reported in the log.
- A module restored from a backup while offline is registered with its address, so it is no longer invisible to everything that works by address, and a second restore updates it instead of creating a duplicate.
- A router error or an unusable response is no longer passed on as a module list: the hub falls back to the addresses it already knows, and a start without any module list fails instead of coming up as an installation without modules.
- A module is no longer dropped at start-up for a missing mirror that could not fill in the first place: the hub waits longer, has the router rebuild its module mirror once (which only works in operate mode) and gives the module a second chance. A router that gives no answer at all no longer counts against the module either.

### Changed
- A module whose forward table could not be healed (F3) is now logged when it happens and when it clears — until now the state was only visible in the module fault list, although the module looks healthy everywhere else.

## [3.5.9] — 2026-09-12

### Fixed
- A module in factory state (area 0 and address 0) can be learned again: when nobody answers the serial broadcast, the address and the router id are now written with a second, area-0 addressed pair of commands.

### Changed
- Bundled firmware updated: router VM V4.0 Rev 14 (replaces Rev 13, which the rescue path requires).

## [3.5.8] — 2026-09-09

### Changed
- The hub's MAC addresses are read more robustly: interfaces with other names (eno1, enp3s0, enx...) are recognised, virtual interfaces are ignored, and a missing one no longer prevents the start.
- A token file that cannot be interpreted is now reported as such instead of as "cannot open the file", which pointed at the wrong cause.

## [3.5.7] — 2026-09-07

### Fixed
- A router read that fails is no longer mistaken for "the router has no lists", which could replace all areas with a single "House" and delete the global flags and collective commands on the next save.
- A failed upload of the router lists is now detected and repeated at once — an aborted upload used to leave the router with an empty list table without any notice.
- Saving reports it when the areas, flags and collective commands could not be stored in the router, instead of always claiming success.
- Home Assistant is told that the lists are unavailable instead of receiving an empty set, so it keeps its existing entities and retries.

## [3.5.6] — 2026-08-03

### Fixed
- Saving the cover autostop delay as -1 ("inactive") no longer fails with an HTTP 500 error.

## [3.5.5] — 2026-07-29

### Added
- Automations can now be configured for the Smart Sensor: an event from another module can change its temperature setpoint or switch its controller between heating and cooling.

### Changed
- Bundled firmware updated: SC Touch RMT v6.0 rev 08 (older revisions are removed so the module firmware is selected unambiguously) and Smart Sensor UGTF-1 V1.2 01.

## [3.5.4] — 2026-07-06

### Added
- The router serial number is generated and written back when the router has no valid one (does not start with "004001"), analogous to the module serial.

## [3.5.3] — 2026-07-06

### Changed
- Forward-table self-healing now re-collects in server mode (a short config-mode window) instead of operate mode, where the re-request never completed against the live mirror; F3 is only flagged after the server-mode heals fail.

## [3.5.2] — 2026-07-05

### Added
- A module address learned or created ("Moduladresse auf Kanalpaar anlernen/anlegen") is read in immediately, without a SmartHub restart.

### Changed
- "Moduladresse entfernen" now also drops the module from the running state and frees its address, so it can be re-learned on another channel right away (no restart).
- Router diagnosis: the "Moduladresse entfernen" input is aligned one column to the right with the other single-value fields.

## [3.5.1] — 2026-07-05

### Added
- Operate-mode runtime fault detection with per-module Home Assistant `SYS_ERR` events, so a hung or timed-out module is visible without a mode switch.

### Changed
- Per-module boot status (cmd 106) is now fetched on demand instead of back-to-back with the router status, which the router used to drop.

### Fixed
- Day/night schedule from an older SmartHub (firmware mode 2 + light 0) is now shown as "Zeit oder Helligkeit" instead of the misleading "nur Zeit".

## [3.5.0] — 2026-06-25

### Added
- Automation editor: the colour LEDs (Ambient + 4 corners) can now be toggled ("wechseln").
- Settings: new "Moduladresse entfernen" action to remove a module address from the router.
- Progress popup with a result log during module-table transfers and when learning a module address.

### Changed
- Module-table transfer reworked: addresses are (re)assigned by broadcast, reaching a module on any channel and even in factory state 0,0; the router maintains its own address table.
- Adding or deleting a module now works the same offline and online (delete resets the module to 0,0).
- Smoother, continuous progress bar and clearer per-module status during transfers.
- Automation editor: button triggers select the press type first, then the name; entity selectors keep referenced-but-unnamed entries instead of dropping them.
- Config and diagnostics actions now wait for the bus instead of being silently dropped when it is briefly busy.
- Bundled firmware updated: router VM V4.0 Rev 13, RC Compact RMK v4.6 rev 07, SC Touch RMT v6.0 rev 05.

### Fixed
- Backup restore no longer loads the wrong module's data and no longer fails (HTTP 500) on high addresses; address and module type are matched (Smart Controller XL-2 01/02 and 01/03 are interchangeable).
- "Moduladresse entfernen" now actually removes the module, and deleted modules are reliably dropped from the router.
- In-place address swaps no longer wipe a module's automations or lose group membership; automations triggered by a moved module follow its new address.
- Saving settings or automations no longer fails when a Home Assistant status poll arrives mid-upload.
- More robust module-table transfer and startup read-in (waits for the router mirror; faulty modules are detected instead of read with garbled data).
- Fixed a spurious warning when setting the system or a group mode at runtime.

## [3.4.0] — 2026-06-17

### Added
- Per-module problem monitoring and forward-table self-healing, with module fault codes shown in the overview.
- Free-text messages can be sent to a module's display (requires supporting module firmware).
- Long button presses ("Tastendruck lang") are available for all room controllers and the Smart Controller Mini, not only the Touch.
- Settings and automation saves now show the same progress bar as a file upload, with a per-module/phase title.
- Updated bundled firmware: RaumController RMG v4.5 f4 / RMG1 v4.6 0f, RC Compact RMK v4.6 05, router VM V4.0 Rev 11.

### Changed
- Module faults shown as per-module single-bit F-codes with tooltips (including a dedicated mirror-problem code).
- Automation display puts the short/long qualifier before the button name.

### Fixed
- A module firmware update can no longer brick the integration (oversized files are rejected; the network block is always released).
- Configuration export no longer crashes after saving a module's climate-control settings.

## [3.3.2] — 2026-06-12

### Added
- Router diagnosis log viewer in the settings page (browse/swipe the stored logs).
- Forward table is shown as an HTML page instead of a file download.

### Changed
- Diagnosis log restructured (frozen + live blocks, latest first); forward table uses the sortable table style.

### Fixed
- Hub overview page builds fast again (no redundant per-load firmware/info reads).
- Swiping past the ends of the log history no longer reloads the page.

## [3.3.1] — 2026-06-12

### Added
- Commands log shows the heal/wedge counters.

### Fixed
- Router firmware version is parsed correctly.
- Communication test page no longer returns HTTP 500 when error modules are present.
- System documentation titles the hub sheet correctly.

## [3.3.0] — 2026-06-11

### Changed
- Comprehensive, fully-typed hardware-free test suite (mypy --strict clean, 95% coverage gate).

### Fixed
- Event server recovers from serial glitches instead of dying silently.
- All three dimmer types get the dimmer settings UI and commands.
- GSM SIM-PIN encode/decode/send fixed (4-digit PINs round-trip).
- Automation editor handles invalid/empty selections without crashing.
- Numerous smaller correctness fixes (see developer_doc.md).

### Removed
- Dead code in several handlers.

## [3.2.3] — 2026-06-08

### Added
- Apache-2.0 LICENSE, CHANGELOG.md, project metadata, and GitHub Actions CI.

### Changed
- Adopted the habitron_client Ruff rule set; safer file handling.
