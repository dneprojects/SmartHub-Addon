# Changelog

## [Unreleased]

### Added
- Page "Smart Training" while the Home Assistant app of that name runs: switch, pause and start the wake word training, see its state, results and charts, activate a net, reset one wake word or all. The page keeps itself up to date. The training pauses while the hub is busy.
- Page "Smart Training": rating of the net in use, comparison with the old net, everyday use, development and recordings per wake word, all on one page (Smart Training 0.2.3).
- Page "Smart Training": swipe, tilt wheel or arrow keys left/right change the wake word and stay at the same section.
- Page "Smart Training": the chart of the nets shows the total of the net used until then beside each new one.
- Tile "Smart Training" on the start page while that app runs, with a note on errors, a pause, a training or a new net nobody has looked at yet.
- Document "Smart Training" on the page "Dokumentation", while that app runs.
- Dark scheme, automatic: follows Home Assistant, the Habitron app or the device.

### Changed
- Clearer texts on the tiles "Hub" and "Module" of the start page.
- The numbers in the step chips stand in the middle.
- The progress bar of firmware updates is red like all others.
- A chosen module on the update page carries a red bar at the bottom instead of a red frame.
- Grey and orange texts are darker in the light scheme, easier to read.
- Device photos are cut out and stand free on the page, without a light box in the dark scheme.
- The line below a page title stands a little apart from it; on the home page it no longer repeats the version.
- Bundled SC Touch app 1.5.36.
- Bundled Fanser firmware FANKEY V2.0 rev 74: after a reset the module uses the finger numbering of new ekey readers at once.
- SC Touch: new nets for the wake words Smart Touch and OK Touch; an own threshold for these two starts again at 0.9.
- SC Touch: a second check keeps the wake words OK Touch and OK House apart.
- SC Touch: the switch for sending wake word recordings goes off once with the update, please switch it on again where wanted.
- Firmware updates wait only while a reachable module has a new address, another channel or its removal open; missing or unreachable modules and open settings or automations no longer block them. The message names the modules.

### Fixed
- A stored plan brings back only what was still open in it; automations, groups and modules changed since stay as they are.
- The menu entry "Smart Training" has its icon on the start page too.
- The search for a missing module at every start, announced for 4.0.11, never ran; now it does.
- The hub waits until the router has read all modules again after a missing one came back, instead of starting without any module.
- SC Touch: a command spoken quietly or from a distance is no longer cut off after 3 seconds.
- SC Touch: about 12 % of the microphone sound was lost.
- SC Touch: the confirmation tone was missing at the first wake word after a start of the app.
- Updating all modules at once no longer counts planned or missing modules in.
- Firmware updates of the Fanser (Smart Com E), Smart Detect 180-2, Smart Sensor and Smart Dim-2 are offered again.
- Firmware of the Fanser can no longer be sent by mistake to an older keypad, which reports the same type.

## [4.0.12] — 2026-12-25

### Changed
- Bundled SC Touch firmware RMT v6.0 rev 12 and app 1.5.27.
- SC Touch: the display no longer disturbs the upload of automations.
- SC Touch: Ambient Light sends far less data to the module, and none while it does not answer.
- SC Touch: the state of Ambient Light and corner LEDs is right again after a restart of the module or the router.
- SC Touch: a corner LED switched on without a color takes its last one.
- SC Touch: wake words are checked a second time, fewer false triggers.

### Fixed
- Uploading automations: a package the module did not answer is sent again instead of being skipped; the upload no longer breaks off with "Antwort 250".
- Saving module settings: a setting the module did not answer is sent again; if it still does not answer, this is reported.
- As Home Assistant app the hub no longer announces itself to all devices in the network: no more "API connection from … refused" warning at the start because of a TV or monitor.
- A first failed try to hand the pairing data to Home Assistant is no longer shown in the log; it is repeated anyway.

## [4.0.11] — 2026-12-24

### Changed
- Bundled SC Touch firmware RMT v6.0 rev 10: the LED command no longer overwrites contrast, language, set temperature and the number of direct commands.
- Bundled SC Touch app 1.5.25: the display no longer wakes itself up right after dimming.
- A missing module planned from its backup shows as "Fehlt" instead of "Neu"; the transfer asks it once and notes that it is still gone instead of reporting an error.
- A missing module is looked for at every start of the hub; back, it is an ordinary module again with its own configuration.

### Fixed
- SC Touch app renews its Home Assistant token before it expires: no more "Login attempt failed" notices after a longer connection break.
- A missing module alone no longer offers "Übertragen" nor puts Einrichten first on the start page, and no longer blocks firmware updates and backups.
- A system file loads while a module is missing; the missing module takes the file's configuration as its plan.
- A module marked missing by hand in the plan file is treated like one planned as missing: back, its configuration from the backup is not kept for the transfer.
- Loading a module file or backup: a transfer that broke off is reported with its reason instead of as a wrong module type.

## [4.0.10] — 2026-12-21

### Changed
- Bundled SC Touch app 1.5.23 and firmware RMT v6.0 rev 0f.
- SC Touch: a direct command triggered on the display also runs the module's own rules.
- SC Touch camera: the picture section can be moved in the preview; resolution selectable (normal/high) where the camera offers a higher 4:3 one.
- SC Touch: a short press of the middle button closes the settings and the side menu.
- SC Touch: the dimmed display wakes from motion value 10 (was 5).
- SC Touch: the app restarts by itself after a system update ended it; to be allowed once per device (Settings, Display).
- SC Touch: wake words retrained, far fewer false triggers.

### Fixed
- SC Touch: the link to the module comes back by itself after the USB connection dropped, e.g. while flashing.
- SC Touch camera: the preview in the settings appears without a running stream.

## [4.0.9] — 2026-12-19

### Changed
- Bundled SC Touch firmware RMT v6.0 rev 0e and app 1.5.16: a renamed module reaches its panel at once; room climate from a Shelly BLU H&T.
- SC Touch app: the USB communication line on the start page is hidden by default; it can be switched on under System information, Communication.
- SC Touch app: new display setting dims the ambient light to half brightness when the display dims (off by default).
- SC Touch app: button to request the module's init by hand (System information, Communication).
- SC Touch camera: picture format selectable (4:3 landscape, 1:1, 3:4 portrait), always the full sensor width.
- SC Touch camera: preview still with the cropped area dimmed; crop at the top only as an option; sensor size shown.
- SC Touch firmware: motion detector less sensitive.

### Fixed
- Loading a module file into an SC Touch: the panel app gets the new module name.
- Start page: a link from Home Assistant to a module page opens it once; the start page no longer jumps back to it.
- App: Home Assistant is reloaded again after the app was updated or restarted.
- Log: a module the router never heard from is listed as not responding instead of a setup error with its empty type.

## [4.0.8] — 2026-12-18

### Added
- Home Assistant reloads the Habitron integration after a transfer, saved settings or a restore (integration 3.5.2 or later).

### Changed
- Module settings and automations are refused during a transfer and keep the form.
- Einrichten: „Verwerfen“ asks first while changes would be lost and names them.

### Fixed
- A second browser tab's wait popup no longer shows another tab's progress.

## [4.0.7] — 2026-12-18

### Changed
- Module tiles show planned changes as a chip (Neu, Adr. 15, Kanal 5+6, Automationen, Einstellungen) or their number; the module page lists them all.
- A module's address shows where it answers until the transfer.
- Start page: Einrichten comes first while changes are not transferred; the card „Planung offen“ is gone.
- Einrichten: new tile „Übertragen“ with the changes per module; „Übertragen“ in the bar is inactive with nothing to transfer.
- The tile to go on with has the focus: Enter opens it. Tiles show focus by a short red bar.
- Module verwalten: „Neustart“ is now „Verwerfen“.

### Fixed
- Swapping modules on different channel pairs no longer drops one from the router's channel table.
- Loading files and firmware updates are refused during a transfer instead of running after it.
- A refused firmware update shows its reason as a message.

## [4.0.6] — 2026-12-17

### Fixed
- Module verwalten: a module without serial number (e.g. BM180 with firmware V1.1) is no longer removed from the router at Übernehmen.
- A silent module is not planned from a backup when its serial number now belongs to another module; Übertragen never moves a module of the installation to a new module's address.
- Transfer: new modules keep their plan if the transfer stops; a planned module that is not connected costs one try instead of three; two modules left on one free address get one each.
- Stored plan: one that fails to load no longer stops the hub and holds the transfer until it is loaded or dropped; each router keeps its own plan file.
- A module planned back to its own address is no change; a module left without address is no longer reported to Home Assistant as module 0.
- Saving only the automations keeps a module's planned settings.
- Address tools and module re-read wait while a plan is open; the start page shows „Planung offen“.
- Module test: no test page for planned or moved modules; a failed test page no longer leaves the router in server mode.
- Smart Com E: the page of a planned module opens; a reader with an empty block no longer causes a server error.
- API: ekey and IR commands find the module by its bus address.
- Module settings: paging through the pages no longer counts as a change.
- Log: planned modules are listed at startup; the stored plan's messages reach the log again.
- Look: more space between address and state chip; „Ändern“ buttons as high as their fields; slimmer fields and buttons on the phone.
- Image build about 10 minutes faster.

## [4.0.5] — 2026-12-17

### Added
- Installer: a system file whose modules sit elsewhere or are missing loads as a plan; Übertragen sets the addresses by serial number and writes the configuration.
- Module verwalten: serial numbers are shown and can be corrected until a module is transferred; addresses can be swapped by typing them in.
- Module verwalten: a silent module can be planned from its newest backup and keeps its configuration for when it is back.
- Planned modules, addresses and configuration survive a restart of the hub.
- Übertragen: the result comes first, the steps and the protocol below, with download and Erneut übertragen.
- Module tiles show the address as a coloured chip: online, planned, offline.
- Smart Com E: card Auswertungen with access log and stored users, both exportable.
- Smart Configurator for Windows: works with the router on a USB serial adapter, with diagnosis, module test and updates; without a router it is a planning tool.
- Smart Configurator for Windows: own handbook for planning and commissioning, with Habitron's product sheets.

### Changed
- Runs on Python 3.14.
- Modules carry their product names everywhere (e.g. Smart Controller Compact, Smart Dim, Smart Com E).
- License page: each list names where its source code is; new card for Home Assistant OS.
- Bundled firmware: SC Touch RMT v6.0 rev 0d, RC Compact RMK v4.6 rev 0a.
- Firmware update: the tile shows "Flashen" with its percent, a bar the progress of all modules, a red frame the module being flashed.

### Fixed
- Übertragen: address changes, swaps and new modules work reliably; settings and automations reach every module at its address.
- Modules take settings and automations reliably; a refused list keeps the module's automations.
- Reading in modules and restarting the router wait as long as the router needs.
- Firmware updates and the daily backup wait while planned changes are open.
- Module settings: the last free list entry can be added; a full list locks "anlegen", not "entfernen".
- System settings: new module addresses skip addresses already taken.
- Automations: rules with an unnamed element can be changed.
- Handbook: product sheets open.
- Error messages in German.
- Smart Configurator for Windows: planning without a router keeps areas, groups, flags and collective commands; the license page opens at once.

## [4.0.4] — 2026-12-15

### Changed
- License page: each list is a collapsible card, one open at a time.
- License page and license texts: a close button leads back.
- Smart Center introduction: new system pictures.
- New module pictures for Smart Controller Compact and Smart Controller Touch.
- Home Assistant add-ons are called apps throughout.

### Fixed
- Pages without side menu (handbook, licenses, messages) centre their buttons under the content, also in wide windows.
- The license table lists every installed package of the hub, its dependencies included.
- License lists for Home Assistant Core, OS and the Habitron integration are current (Home Assistant 2026.12.2).

## [4.0.3] — 2026-12-14

### Security
- As Home Assistant app the web interface answers only through Home Assistant, on every page.

### Fixed
- Opening the license table no longer stops the hub for minutes.

## [4.0.2] — 2026-12-13

### Changed
- Handbook pictures show the current look.

### Fixed
- Smart Detect, Smart Nature, Smart Input and Smart Sensor: no false F3 message "Weiterleitungstabelle nicht geheilt".

## [4.0.1] — 2026-12-13

### Added
- Smart Key: "ekey prüfen" in Diagnose shows finger numbering, ekey reader and how many taught fingers the reader holds.
- Smart Key: the module page shows the ekey reader number.

### Changed
- Dialogs: the page behind is dimmed; only the dialog's buttons or Escape close it.

### Fixed
- Smart Key: deleting a user removes all of its fingers from the ekey reader.
- Smart Key: a finger is added only once the reader has stored it.
- Smart Key: teach-in time 120 s by default.

## [4.0.0] — 2026-12-13

### Changed
- Smart Configurator in the common Habitron look: cards, picture tiles, dialogs and tables, also on phones.
- Start page with tiles for Hub, Router, Module and Dokumentation.
- New handbook in the app with search, contents and glossary; "?" opens the matching section. The PDF handbooks are gone.
- System documentation (Dokumentation erzeugen) in the Habitron look.
- Settings and automations: "Speichern" and "Übernehmen" only after a change; "Abbruch" asks before discarding changes.
- Automations: a click selects a rule, a double click opens it; arrow keys and Enter work too.
- All tables sort by their columns, dates included.
- Updates and restore: firmware or backup chosen from one list; modules for an update chosen as tiles.
- Paging through the pages with wheel, swipe and arrow keys.
- Labels on the Smart Controller Touch: one field of 32 characters.
- Router testen: new card Router warten with diagnose log, forwarding table and restart.

### Fixed
- Smart Key: the event log shows all entries and can be saved as a file.
- Smart Configurator for Windows: router and module pages open again.
- Router page opens with an unknown router mode.
- System documentation: correct file store size.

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
