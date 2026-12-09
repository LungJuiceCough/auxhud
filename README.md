<p align="center">
  <img src="images/auxhud-banner.svg" alt="AuxHUD" width="100%">
</p>

<p align="center">
  <b>Your tablet, wired into the cockpit.</b><br>
  <a href="https://github.com/LungJuiceCough/auxhud/releases/latest"><b>Download the latest release</b></a> ·
  <a href="https://auxhud.com">Website</a> ·
  <a href="https://discord.gg/6G2VhpkDn7">Discord</a>
</p>

AuxHUD turns a tablet, phone, touch laptop or spare monitor into touch-screen cockpit displays and switch panels for Star Citizen. A small hub app on your gaming PC reads the game's own local telemetry and game files, and serves the screens to your devices over your home Wi-Fi. The panel beside your HOTAS reads and works like part of the ship, and the **Ready Room** gives you a desk full of planning tools for before and after you fly.

![Industrial on the Combat layout, Mil-Spec in quantum travel, Heritage on the Mining layout](images/cockpit-themes.gif)

## Contents

- [Three cockpit styles](#three-cockpit-styles)
- [In the cockpit](#in-the-cockpit) · [MFD pages](#mfd-pages) · [Quantum travel](#quantum-travel) · [MINE](#mine-the-mining-solver) · [Arrange](#arrange-your-own-panels)
- [The Ready Room](#the-ready-room): [Fitting](#fitting) · [Crew board](#crew-board) · [Pilot log](#pilot-log) · [Star map](#star-map) · [Trade](#trade-desk) · [Mining](#mining-desk) · [more](#and-more)
- [Logs and records](#logs-and-records) · [Party and friends](#party-and-friends) · [More than one screen](#more-than-one-screen)
- [Install](#install) · [Set up Star Citizen telemetry](#set-up-star-citizen-telemetry) · [Connect a tablet or phone](#connect-a-tablet-or-phone)
- [Ship controls (Keys mode)](#ship-controls-keys-mode) · [Privacy: what goes online](#privacy-what-goes-online) · [Updates](#updates)
- [What the game reports](#what-the-game-reports) · [Troubleshooting](#troubleshooting) · [Known limitations](#known-limitations)

## Three cockpit styles

Each style changes the whole cockpit, not only the colors: the screens, switches, gauges, fonts, motion and sounds. Pick one in **Systems → Display**.

- **Industrial:** rugged and cheap to build. Amber CRT screens, stencil lettering, hazard stripes, chunky breakers and paddles, worn metal.
- **Mil-Spec:** military avionics. MFDs with bezel keys, annunciator panels, guarded and lever-lock switches, a disciplined night-friendly layout.
- **Heritage:** the bridge of a classic capital ship. Slate-blue armored steel with cut corners, steel keys in dark niches, ice-blue slit lamps and glass readouts. It plays the game's own cockpit sounds, read from your install.

![Heritage on the Flight layout, SHLD page](images/cockpit-heritage-flight.jpg)

<p>
  <img src="images/cockpit-industrial-mining.jpg" alt="Industrial on the Mining layout, JOB page" width="49%">
  <img src="images/cockpit-milspec-combat.jpg" alt="Mil-Spec on the Combat layout, PWR page" width="49%">
</p>

## In the cockpit

**Controls that feel like hardware.** Breaker paddles, toggle and rocker switches, a gear handle, rotary knobs, a throttle quadrant, gauges, tapes, odometers and annunciator matrices. Switches throw, keys press down and lamps warm up, with switch sounds and vibration. Self destruct and eject sit under hinged covers, so you cannot set them off by accident.

**A layout for every job.** Flight, Combat, Mining, Salvage, Travel, Custom and On Foot. The layout can switch by itself when you sit down, change seat or get up, and it remembers what you picked in each ship and seat.

**Alerts** for overspeed, low fuel, gear and pull-up, with optional voice callouts. They all start off; switch on the ones you want in **Systems → Audio**.

### MFD pages

The MFD in the middle of the cockpit has pages you flip with its side keys. Page keys light amber or red when a system reports a fault. Any tab can show any page, and the **Custom** layout can have a **second MFD** with its own pages.

| Page | What it shows |
| --- | --- |
| **SHLD** | A 3D hologram of the ship you are sitting in, drawn from the models in **your own** game install, with a ring for its shield sides. Drag to turn it, pinch to zoom. |
| **QT** | Quantum travel: your destination, spool and calibration, then the tunnel with distance and ETA (see below). |
| **PWR** | Power keys for engines, shields and weapons, with lamps for the power plant, life support, radar and coolers. A pip version is also available. |
| **MINE** | A mining solver: type a rock's mass and resistance, and it tells you if your laser breaks it (see below). |
| **WPN** | Weapon groups, gimbal mode, countermeasures. |
| **STAT** | Every system at a glance, plus gear, doors, locks and lights. |
| **JOB** | Your active mission and every clock you are waiting on: refinery jobs, timers, the Executive Hangar. |
| **CARGO** · **ROUTE** · **LOG** | Unsold cargo with the best place to sell it, trade runs that start near you, and tonight's flying and money. |

<p>
  <img src="images/hologram-industrial.gif" alt="SHLD hologram, Industrial" width="49%">
  <img src="images/hologram-milspec.gif" alt="SHLD hologram, Mil-Spec" width="49%">
</p>

The hologram turns and banks with your flight. The model is read from your own game install when you sit in the ship; no game models ship with AuxHUD.

### Quantum travel

When you go into quantum, the ship's shields drop on the SHLD page, the ship flies out of the picture and into the QT page, and the tunnel runs until you arrive. Then it flies back. You can turn this hand-off off per screen in **Systems → Device**, and the older QT page is still in the MFD page picker.

Today's live game only writes the route and the arrival to its log, so on live the QT page shows your route until you arrive. The spool, calibration, tunnel and ETA come alive on game builds that report quantum travel in telemetry. The clip below is from AuxHUD's simulator.

<p>
  <img src="images/qt-industrial.gif" alt="SHLD to QT hand-off and tunnel, Industrial" width="49%">
  <img src="images/qt-heritage.gif" alt="SHLD to QT hand-off and tunnel, Heritage" width="49%">
</p>

### MINE, the mining solver

Type the mass and resistance from your scan on the keypad. One lamp gives the answer: **SOLO** (your laser alone), **GADGET** (with the gadget you pick), **CREW** (how many lasers it takes) or **NO BREAK**. It uses the mining head you actually have fitted, from your saved loadout or the stock one. The rule is a community estimate, and the page says so.

<p align="center">
  <img src="images/mine-milspec.gif" alt="MINE page working out a rock" width="75%">
</p>

### Arrange your own panels

Tap **ARRANGE**, then any empty cell. A parts tray shows every control as it will look on your panel. Pick one, give it a legend, and search the game's actions by name, with your own keybinds shown next to each. Move and resize anything by its corner tabs.

![Adding a control in Arrange](images/arrange-industrial.gif)

## The Ready Room

The desk side of AuxHUD, for planning before you fly and looking back afterwards. Open it with the **READY ROOM** key at the top of every screen. Wide screens get a desk layout with the tools down the side. It works with a mouse and keyboard on the PC, and by touch on a tablet.

### Fitting

Plan ship loadouts from your own game files. Pick a ship and see its real hull with every changeable hardpoint marked on it, then swap parts slot by slot.

- Each part shows how it compares with the one fitted, and the totals track against stock: DPS, shield HP, power, EM, IR and CS.
- **POWER:** the pip budget, cooling, and signatures for the whole build, in SCM or NAV.
- **SHIP:** weapons, defense, hull, flight, quantum and thrusters, plus mining numbers on mining ships.
- **COMPARE** up to four loadouts side by side, with the best in each row lit.
- Save a loadout per ship, send the parts you still need to **Shopping**, and it fits them for you once they're bought.
- **Share** a loadout: **SHARE** makes a link, **SEND** gives it straight to a friend, and **IMPORT** adds a shared loadout to your hangar. Loadouts posted in the AuxHUD Discord have an **Add to my hangar** button.

![Fitting in Heritage](images/fitting-heritage.gif)

### Crew board

Find people to fly with. Search pilot cards by what they fly and when they fly, sort by shared flying hours, and send a crew request. A request goes through the AuxHUD service, so your friend code is only shared when the other player accepts. Your own card is off until you switch it on in **Systems → Account** (needs an AuxHUD account). Link AuxHUD in the AuxHUD Discord to get the **VERIFIED** role.

![Crew board](images/crew-board-industrial.gif)

### Pilot log

Your career in one page: flight hours, landings, quantum jumps and ships flown, hours per ship, and 19 ribbons with the date you earned each one.

**SUMMARY** turns tonight, this week or all time into a card drawn in your cockpit's style. Copy it as text, save it as a picture, or send it to the AuxHUD Discord (switch that on first in **Systems → Account**).

<p>
  <img src="images/summary-industrial.jpg" alt="Pilot log summary, Industrial" width="32%">
  <img src="images/summary-milspec.jpg" alt="Pilot log summary, Mil-Spec" width="32%">
  <img src="images/summary-heritage.jpg" alt="Pilot log summary, Heritage" width="32%">
</p>

<p>
  <img src="images/pilot-log-milspec.jpg" alt="Pilot log, Mil-Spec" width="49%">
  <img src="images/pilot-log-industrial.jpg" alt="Pilot log, Industrial" width="49%">
</p>

### Star map

Every named place in a system, from your own game files. Tap a planet and the map flies to it. **FIND** shows where to buy an item, sell a commodity, refine, repair, refuel or get medical help. It marks where you are and draws your last quantum trips.

![Star map flying to Hurston and Arial](images/star-map-industrial.gif)

### Trade desk

The best cargo runs for your ship's hold and your funds, with the reason a run stops where it does (hold full, stock, demand or funds). It also has a price board for each commodity, and your own runs and profit per hour read from the game log. **SHOW ON STAR MAP** draws the route.

![Trade desk](images/trade-industrial.jpg)

### Mining desk

Where to mine each ore, how it behaves under the laser, and what it sells for. Track your refinery jobs, with a countdown, an alarm on your phone, and a **crew split** of the payout that you can copy for Discord or send to your party.

<p>
  <img src="images/mining-milspec.jpg" alt="Mining desk, ore sheet" width="49%">
  <img src="images/mining-crew-split-industrial.jpg" alt="Mining desk, crew split" width="49%">
</p>

### Blueprints

Every crafting blueprint, with the game's description, what each material's quality does to the item, where to mine the material, and which missions give the blueprint. Blueprints you receive in game are ticked off from your game log.

![Blueprints](images/blueprints-industrial.jpg)

### Executive Hangar

The Executive Hangar's door lights, a countdown to the next open or close, and the coming cycles in your local time. The timing comes from a community tracker, and you can correct it in game with **SYNC**.

![Executive Hangar timer](images/exec-hangar-industrial.jpg)

### And more

- **Missions:** plan a mission, follow game contracts as they happen, and split the pay by shares, percent or fixed amounts.
- **Earnings:** aUEC per hour by ship and by activity.
- **Records** and **Replay:** a service record for each ship, and any Black Box flight played back, or two side by side.
- **Shopping:** browse every item sold in shops with prices, pick the shops with the fewest stops or the lowest cost, and share a squad cart with your party. Items you buy in game tick themselves off.
- **Patch:** after a game update, AuxHUD compares the new build with the last one and tells you what changed for you, such as a keybind that lost its key or a ship that was renamed.
- **Stream:** overlays for OBS on the PC: flight, health, crew, deaths, earnings, ship record, a session recap and a live strip chart.

<p>
  <img src="images/patch-day-milspec.jpg" alt="Patch check" width="49%">
  <img src="images/stream-overlays-industrial.jpg" alt="Stream overlays" width="49%">
</p>
<p>
  <img src="images/replay-milspec.jpg" alt="Flight replay" width="49%">
  <img src="images/records-industrial.jpg" alt="Service records" width="49%">
</p>

## Logs and records

- **Logbook:** where you are, your quantum jumps, missions, blueprints and play time, read from the game log.
- **Manifest:** cargo orders from the kiosks and the freight lift.
- **Black Box:** a flight recorder with strip-chart lanes, an event tape and CSV export.

<p>
  <img src="images/logbook-industrial.jpg" alt="Logbook" width="49%">
  <img src="images/black-box-milspec.jpg" alt="Black Box" width="49%">
</p>

## Party and friends

Fly with friends who also run AuxHUD, and keep an eye on each other from the **PARTY** page.

![Party crew page](images/party-industrial.png)

1. On the PC, open **Systems → Party**, check that **Party link** is on and set your callsign.
2. Under **Add a friend**, share your friend code (`FRD-…`) with a friend and enter theirs, or meet them on the [crew board](#crew-board). Once you have both accepted, the friend shows in your list as OFFLINE, ONLINE, IN GAME or IN PARTY.
3. Choose **HOST PARTY**, then **INVITE** a friend, or ask to **JOIN** a friend's party. The host always decides who gets in, including friends of other crewmates.

A chime and a vibration go off when a crewmate goes down. Crewmates can send each other **crew signals**, share mission plans, pay splits and loadouts, and fill a **squad cart** together.

<p>
  <img src="images/friends-industrial.png" alt="Friends list" width="49%">
  <img src="images/notices-milspec.png" alt="Notices" width="49%">
</p>

Requests and invites arrive at the bell in the top bar, on every screen.

What a party shares: your callsign, health, downed or dead state, place, ship and seat, and the plans, splits, carts and loadouts you choose to send, only with the crew in your party. Friends see only whether you are online, in game or in a party (or nothing, with **APPEAR OFFLINE**). Hubs connect to each other directly: the host's hub asks your router to open one party port (47123 by default), or connects by hole punching. The public Hyperswarm network is used only to find each other. No AuxHUD server is involved. Your friends list stays on your PC.

## More than one screen

- **Tablets, phones and touch laptops:** the Android app or any modern browser. Layouts fit every size, from a phone to a tablet in either orientation to an ultra-wide touch bar. Phones stack the panels in one scrolling column.
- **Several screens at once**, kept in sync. Each one has its own layout and can follow the others' MFD page and layout.
- **A second PC as a screen:** the Windows app finds the hub on your network and opens the cockpit full screen. A borderless window has a grip at each end of the status bar for dragging.
- **In-game overlay bar** on the gaming PC: frame rate, server and shard, time on shard, party lamp and clock, toggled with Ctrl+Shift+F12. It only shows over the game's borderless mode, and it never hooks into the game.
- **Away pager (Android):** a notification on your phone when you drop out of quantum, a crewmate goes down or a timer ends, even with AuxHUD in the background.

<p>
  <img src="images/tablet-industrial.jpg" alt="Small tablet, landscape" width="62%">
  <img src="images/phone-industrial.jpg" alt="Phone, Industrial" width="17%">
  <img src="images/phone-milspec.jpg" alt="Phone, Mil-Spec" width="17%">
</p>

## Requirements

- A Windows PC running Star Citizen. The hub must run on the same PC as the game.
- A tablet, phone or second screen on the same home network: the Android app, or any modern browser (iPad, iPhone, Android, desktop).

## Install

Download from the [latest release](https://github.com/LungJuiceCough/auxhud/releases/latest):

| File | Use |
| --- | --- |
| `AuxHUD-Setup-<version>.exe` | Windows installer (recommended). Adds Start menu and desktop shortcuts and a firewall rule so your screens can connect. |
| `AuxHUD-Portable-<version>.exe` | Windows, no install. Run it from any folder. |
| `AuxHUD-<version>.apk` | Android app (optional). Allow "install unknown apps" for your browser or file manager when asked. |
| `SHA256SUMS.txt` | Checksums. In PowerShell, `Get-FileHash .\<file>` should print the same value. |

The Windows files are not code-signed yet, so Windows SmartScreen may say "Windows protected your PC". Choose **More info**, then **Run anyway**.

The first time it runs on the PC, a short setup walks you through the game link, pairing a screen, the network check and Keys mode. You can open it again from **Systems → Setup**.

## Set up Star Citizen telemetry

AuxHUD reads the game's local telemetry service, which is off by default. In AuxHUD, open **Systems → Game link** and run **Game setup check**: it finds your install and can fix the settings for you.

To do it by hand, add these lines to `StarCitizen\LIVE\user.cfg`:

```
grpc.client.server.enabled = 1
server.game.telemetry.enabled = 1
```

then run this once in PowerShell, and fully close the RSI Launcher before starting the game again:

```powershell
setx GRPC_CLIENT_SERVER_ENABLED true
```

AuxHUD finds the game wherever the RSI Launcher installed it, on any drive. If it still can't, set the location under **Telemetry source** in **Systems → Game link**; the NO SIGNAL message says what is wrong with the path.

## Connect a tablet or phone

1. Start AuxHUD on the PC. It runs in the system tray and opens the cockpit on the PC.
2. On the tablet, open the Android app (it finds the PC by itself), or open the address AuxHUD shows in a browser, for example `http://192.168.1.20:8420`.
3. Pair once: on the PC choose **Pair a device…** in the tray menu, then scan the QR code or type the 6-digit code on the tablet.

Paired devices are listed under **Systems → Devices**, where you can rename them, make them view-only or remove them. If Windows is keeping your screens out, the pairing window on the PC says so and opens the right Windows setting.

### Encrypted link

The first time it runs, the hub on your PC makes its own security certificate. Screens that use the **Android app**, or the **Windows app** on a second PC, then talk to the hub over an encrypted link, so nobody else on your network can read or change what passes between them.

- **Locked to your PC.** When the app pairs (or scans the hub's QR code), it remembers that hub's certificate. If a different machine ever answers at that address, the app refuses to connect and shows **HUB IDENTITY CHANGED** instead of sending anything. If you moved AuxHUD to a new PC or deleted its data folder, scan the hub's QR code again, or choose **Pair again** to start fresh with a new code.
- **Web browsers** (iPad, iPhone, any browser) keep working on the plain home-network link, so you never see browser security warnings. Pairing still protects them.
- **Systems → Devices** marks each screen **Sealed** (encrypted app) or **Open** (web browser). Switch on **Encrypted screens only** at the PC to turn away Open screens. A screen that is turned away is told why.

## Ship controls (Keys mode)

Star Citizen does not yet open a control interface to outside apps, so AuxHUD can press your own keybinds instead. The **API** setting on the same switch is already built in, ready for when the game opens that interface. Turn Keys mode on at the PC in **Systems → Keys**, then pick **Keys** with the **CTRL** key in the bottom bar.

![Keys mode](images/keys-milspec.jpg)

- AuxHUD reads the game's default keys and your own changes, and notices when you change them in game.
- Keys are only sent while Star Citizen is the active window. **Bring game to front for key presses** puts the game back in front first, and **Give focus back after the press** returns you to the window you were in.
- Switches check the ship's state first, so "gear down" does nothing if the gear is already down.
- Weapons fire is never sent. Self destruct and eject sit under guarded covers.

## Privacy: what goes online

Only devices you pair can connect, and only on your home network. There is no remote access from outside your home. **Systems → Privacy** lists everything that leaves your PC, and why, each with its own switch at the PC:

| Part | What it does | Starts |
| --- | --- | --- |
| Update check | Asks GitHub for the newest AuxHUD release. Sends only the app version. | On |
| Prices | Downloads public price lists (items, shops, commodities, ship holds) at most twice a day. Nothing about you is sent. | On |
| Executive Hangar timing | Downloads the community tracker's timing twice a day. Nothing about you is sent. | On |
| Party and friends | Hub-to-hub links with the friends you add (see above). | On |
| AuxHUD account | Optional sign-in with Discord on the PC. Needed for the crew board, loadout links and Discord posts. | Off until you sign in |
| Crew board | Your pilot card and crew requests, through the AuxHUD service. | Off until you switch it on |
| Discord posts | A pilot log summary or a loadout, only when you press Send or Post. | Off until you switch it on |

![Systems, Privacy](images/privacy-milspec.jpg)

## Updates

When a new version is out, the tray menu says so, a lamp lights on **Systems → Server**, and the bell on every screen shows it. In the Windows app and the Android app, **Get update** downloads and installs it for you. On other devices the key opens the download page. The check can be switched off on the PC.

![Update notice](images/update-industrial.png)

## What the game reports

Some data is not provided by the game yet. AuxHUD is already built to use it as soon as the game does.

| Data | Source |
| --- | --- |
| Speed, G-force, altitude, vertical speed, heading | Live telemetry |
| Fuel, boost, countermeasures, weapon groups | Live telemetry |
| Flight assists, gear, lights, doors, power and warning lamps | Live telemetry |
| Health, oxygen, aUEC, seat and crew role | Live telemetry |
| Quantum drive state, spool, calibration and ETA | Live telemetry on game builds that report it; otherwise the route and arrival from the game log |
| Location, quantum trips, missions, blueprints received, kiosk orders, play time | Game log |
| Ships, items, loadouts, blueprints, ores, the star map, ship models for the hologram, Heritage sounds | Your own game files, read when needed (never shipped with AuxHUD) |
| Prices | Player-reported price lists (see Privacy) |
| Power pip levels | Set in AuxHUD per ship (the game does not report them) |
| Hull, shield levels, master mode | Ready in AuxHUD; not reported by the game yet |
| Signatures, radar contacts, missiles | Not reported by the game |

## Troubleshooting

- **"Waiting for the game"** or **NO SIGNAL**: run **Game setup check** in **Systems → Game link**, make sure the launcher was fully closed after `setx`, and restart the game.
- **HUB IDENTITY CHANGED** on a tablet or phone: the hub answering is not the one the app paired with (for example a new PC, or the hub's data folder was deleted). Scan the hub's QR code again (**Pair a device…** in the tray menu), or choose **Pair again** on the tablet.
- **Tablet can't find the PC**: both must be on the same Wi-Fi or network, and AuxHUD must be allowed through the firewall (the pairing window on the PC shows **SCREENS BLOCKED** when it isn't). You can also type the PC's address shown in the tray menu. A second PC used as a screen keeps a connection log: **Open connection log** in its tray menu.
- **"The server port is already in use"**: another copy of AuxHUD is running. Close it, then choose **Restart server** in the tray menu.
- **Keys do nothing**: Keys mode must be allowed on the PC (**Systems → Keys**) and Star Citizen must be the active window (or switch on **Bring game to front for key presses**).
- **Friends can't reach your party**: the link lamps on **Systems → Party** show DIRECT, PUNCHED or NO LINK. If your router does not open the port by itself, forward TCP port 47123 to the PC by hand, or let a friend with a direct link host.
- Settings, layouts, loadouts and flight logs are kept in `%APPDATA%\AuxHUD\data`. The installer and the portable app share them. Uninstalling keeps them.
- Still stuck? Ask on [Discord](https://discord.gg/6G2VhpkDn7).

## Known limitations

- The hub runs on Windows only, because it must run next to the game. The screens work on any device with a modern browser.
- Some data is not provided by the game yet (see the table above). AuxHUD shows it as unavailable rather than guessing.
- Prices are reported by players and can be out of date. Each list shows its date.
- The MINE page and Fitting's sustained DPS use community rules, not numbers from the game. Both say so on screen.
- The Windows downloads are not code-signed yet.

## License and disclaimer

AuxHUD is proprietary software, free to download and use under the [AuxHUD license](LICENSE). It includes open-source components listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

AuxHUD is an unofficial fan-made tool. It is not affiliated with, endorsed by, or reviewed by Cloud Imperium Games. Star Citizen® is a registered trademark of Cloud Imperium Rights LLC. AuxHUD uses only the game's official local telemetry, its local game files and key presses you could make yourself. It does not read game memory, and no game files, models or sounds ship with it.
