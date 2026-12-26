<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/auxhud-logo-dark.webp">
    <img src="images/auxhud-logo-light.webp" alt="AuxHUD" width="100%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/auxhud-tagline-dark.svg">
    <img src="images/auxhud-tagline-light.svg" alt="Touch-screen cockpit displays for Star Citizen. Industrial, Mil-Spec and Heritage." width="88%">
  </picture>
</p>

<p align="center">
  <b>Your tablet, wired into the cockpit.</b><br>
  <a href="https://github.com/LungJuiceCough/auxhud/releases/latest"><b>Download the latest release</b></a> ·
  <a href="https://auxhud.com">Website</a> ·
  <a href="https://discord.gg/6G2VhpkDn7">Discord</a>
</p>

AuxHUD turns a tablet, phone, touch laptop or spare monitor into touch-screen cockpit displays and switch panels for Star Citizen. A small hub app on your gaming PC reads the game's own local telemetry and game files, and serves the screens to your devices over your home Wi-Fi. The panel beside your HOTAS reads and works like part of the ship, and the **Ready Room** gives you a desk full of planning tools for before and after you fly.

![Industrial on the Combat layout, Mil-Spec in quantum travel, Heritage on the Mining layout](images/cockpit-themes.gif)

**Works with Star Citizen 5.0.** The game sends far more than it used to, and it now asks for a passphrase before it sends anything. [Set that up first](#set-up-star-citizen-telemetry); it takes one copy and one paste.

## Sneak peek: the new look

AuxHUD is being redrawn, one style at a time. Mil-Spec is first. The keys have cut-in lettering that lights up, the lamps shine on the metal around them, and the levers follow your finger. **It isn't in the download yet**, and it can still change. Industrial and Heritage come after it.

![The Flight layout in Mil-Spec today, then in the new look](images/new-look-wipe.webp)

**Flight:** take off, flip through the MFD pages, then spool up and jump.

![The new look in flight: takeoff, MFD pages and a quantum jump](images/new-look-flight.webp)

**Party:** each crewmate's card shows where they are, with their health, shields and hull below.

![The new Party page, with crew cards and signal keys](images/new-look-party.webp)

**Systems:** the same board that is in 0.1.44, drawn in the new look.

![The Systems board in the new look](images/new-look-systems.webp)

## New for 5.0

- **Shields, hull and flight mode** on your screens, live from the game.
- **Quantum travel:** real spool, calibration, distance and time left. Your phone can buzz you a minute before you arrive.
- **Tracked contract** on the JOB page: what to do next and how long you have.
- **Crime stat**, armistice zones and jurisdiction in the status bar.
- **Emotes:** one panel with all 34 of the game's emotes.
- **Ready-made panels** for the mining laser, remote turrets, scanning, landing, gun sights, speed and throttle, and body and air.
- **Game performance** on the in-game overlay: FPS, frame times, ping, packet loss and server FPS.

Every version's changes are on the [releases page](https://github.com/LungJuiceCough/auxhud/releases) and in #release-notes on [Discord](https://discord.gg/6G2VhpkDn7). The newest one, 0.1.44, added maps of the contested zones, made Systems easier to find your way around, and shows your injuries and your party's.

## Contents

- [Sneak peek: the new look](#sneak-peek-the-new-look) · [New for 5.0](#new-for-50)
- [Three cockpit styles](#three-cockpit-styles)
- [In the cockpit](#in-the-cockpit) · [MFD pages](#mfd-pages) · [Quantum travel](#quantum-travel) · [MINE](#mine-the-mining-solver) · [Games](#games) · [Arrange](#arrange-your-own-panels)
- [The Ready Room](#the-ready-room): [Fitting](#fitting) · [Crew board](#crew-board) · [Market](#market) · [Services](#services) · [Orgs](#orgs) · [Inventory](#inventory) · [Crew notepad](#crew-notepad) · [Careers and Trials](#careers-and-trials) · [Pilot log](#pilot-log) · [Star map](#star-map) · [Zone maps](#zone-maps) · [Trade](#trade-desk) · [Mining](#mining-desk) · [more](#and-more)
- [Logs and records](#logs-and-records) · [Party and friends](#party-and-friends) · [More than one screen](#more-than-one-screen) · [In-game overlay and OPS panel](#in-game-overlay-and-ops-panel)
- [Install](#install) · [Set up Star Citizen telemetry](#set-up-star-citizen-telemetry) · [Connect a tablet or phone](#connect-a-tablet-or-phone)
- [Ship controls](#ship-controls) · [Privacy: what goes online](#privacy-what-goes-online) · [Updates](#updates)
- [What the game reports](#what-the-game-reports) · [Troubleshooting](#troubleshooting) · [Known limitations](#known-limitations)

## Three cockpit styles

Each style changes the whole cockpit, not only the colors: the screens, switches, gauges, fonts, motion and sounds. Pick one in **Systems → Cockpit → Style**.

- **Industrial:** rugged and cheap to build. Amber CRT screens, stencil lettering, hazard stripes, chunky breakers and paddles, worn metal.
- **Mil-Spec:** military avionics. MFDs with bezel keys, annunciator panels, guarded and lever-lock switches, a disciplined night-friendly layout.
- **Heritage:** the bridge of a classic capital ship. Slate-blue armored steel with cut corners, steel keys in dark niches, ice-blue slit lamps and glass readouts. It plays the game's own cockpit sounds, read from your install.

![Heritage on the Flight layout, SHLD page](images/cockpit-heritage-flight.webp)

<p>
  <img src="images/cockpit-industrial-mining.webp" alt="Industrial on the Mining layout, JOB page" width="49%">
  <img src="images/cockpit-milspec-combat.webp" alt="Mil-Spec on the Combat layout, PWR page" width="49%">
</p>

## In the cockpit

**Controls that feel like hardware.** Breaker paddles, toggle and rocker switches, a gear handle, rotary knobs, a throttle quadrant, gauges, tapes, odometers and annunciator matrices. Switches throw, keys press down and lamps warm up, with switch sounds and vibration. Self destruct and eject sit under hinged covers, so you cannot set them off by accident. If those covers open too easily for you, set a longer hold in **Systems → This screen → Touch**.

**A layout for every job.** Flight, Combat, Mining, Salvage, Travel, Custom and On Foot. The layout can switch by itself when you sit down, change seat or get up, and it remembers what you picked in each ship and seat. With the **AUTO** key on, it also switches when you go from combat to quantum, mining or salvage. Pick the layout and MFD pages AUTO opens in **Systems → This screen → Auto**, for all ships or for one.

**On foot**, the middle of the screen shows your own character with the injured parts lit. Health is drawn in ten cells, and the ones an injury took stay out until you're treated.

**Alerts** for overspeed, low fuel, gear, pull-up, a lost shield side, armistice zones, your crime stat and contracts running out, with an optional recorded voice. They all start off; switch on the ones you want in **Systems → This screen → Sound**.

### MFD pages

The MFD in the middle of the cockpit has pages you flip with its side keys. Page keys light amber or red when a system reports a fault. Any tab can show any page, and the **Custom** layout can have a **second MFD** with its own pages.

| Page | What it shows |
| --- | --- |
| **SHLD** | A 3D hologram of the ship you are sitting in, drawn from the models in **your own** game install, with every gun, turret, thruster and door, and a ring for its shield sides. Ground vehicles too. Drag to turn it, pinch to zoom. |
| **QT** | Quantum travel: your destination, spool and calibration, then the tunnel with distance and time left (see below). |
| **PWR** | Power keys for engines, shields and weapons, with lamps for the power plant, life support, radar and coolers. A pip version is also available. |
| **MINE** | A mining solver: type a rock's mass and resistance, and it tells you if your laser breaks it (see below). |
| **WPN** | Weapon groups, gimbal mode, countermeasures. |
| **STAT** | Every system at a glance, plus gear, doors, locks and lights. |
| **JOB** | The contract you are tracking, with the current objective and time left, and every clock you are waiting on: refinery jobs, timers, the Executive Hangar. |
| **CARGO** · **ROUTE** · **LOG** | Unsold cargo with the best place to sell it, trade runs that start near you, and tonight's flying and money. |

<p>
  <img src="images/hologram-industrial.gif" alt="SHLD hologram, Industrial" width="49%">
  <img src="images/hologram-milspec.gif" alt="SHLD hologram, Mil-Spec" width="49%">
</p>

The hologram turns and banks with your flight, and its landing gear, wings and doors move when yours do. The model is read from your own game install when you sit in the ship; no game models ship with AuxHUD.

### Quantum travel

When you go into quantum, the ship's shields drop on the SHLD page, the ship flies out of the picture and into the QT page, and the tunnel runs until you arrive. Then it flies back. You can turn this hand-off off per screen in **Systems → This screen → Auto**, and the older QT page is still in the MFD page picker.

Spool, calibration, distance and time left come from the game's telemetry on 5.0. The clip below is from AuxHUD's simulator.

<p>
  <img src="images/qt-industrial.gif" alt="SHLD to QT hand-off and tunnel, Industrial" width="49%">
  <img src="images/qt-heritage.gif" alt="SHLD to QT hand-off and tunnel, Heritage" width="49%">
</p>

### MINE, the mining solver

Type the mass and resistance from your scan on the keypad. One lamp gives the answer: **SOLO** (your laser alone), **GADGET** (with the gadget you pick), **CREW** (how many lasers it takes) or **NO BREAK**. It uses the mining head you actually have fitted, from your saved loadout or the stock one. The rule is a community estimate, and the page says so.

<p align="center">
  <img src="images/mine-milspec.gif" alt="MINE page working out a rock" width="75%">
</p>

### Games

Press **PLAY** on the MFD for four small games while you wait on a loading screen or a long jump: crack a rock, load a cargo hold, fly an asteroid run or land a ship. Each screen keeps its own best scores, and a leaderboard shows how you compare with other pilots.

### Arrange your own panels

Tap **ARRANGE**, then any empty cell. A parts tray shows every control as it will look on your panel. Pick one, give it a legend, and search the game's actions by name, with your own keybinds shown next to each. Move and resize anything by its corner tabs. **Full snap**, **Light snap** and **Free** set how buttons line up; Free puts them anywhere inside a panel. **+ Panel** adds a ready-made panel, and party blocks put your crew's health, shields and status in any panel.

![Adding a control in Arrange](images/arrange-industrial.gif)

## The Ready Room

The desk side of AuxHUD, for planning before you fly and looking back afterwards. Open it with the **READY ROOM** key at the top of every screen. Wide screens get a desk layout with the tools down the side. It works with a mouse and keyboard on the PC, and by touch on a tablet.

### Fitting

Plan loadouts on the real ship. AuxHUD builds it from your own game files with every part it carries: guns with their barrels, turrets, missiles, engines, thrusters, doors, ramps and fuel tanks. Drag to turn it, pinch to zoom.

**Pick a slot and that part lights up** while the rest of the ship dims. Pick a turret to light it with its guns, or pick one gun. **Swap a part and its real shape appears on the ship.**

![Turning a Hornet, lighting its ball turret, then swapping a wing gun](images/fit-hornet.webp)

Big ships, turrets and ground vehicles work the same way. Every rover, buggy and tank is here too, with its wheels or tracks, turrets, guns and missiles.

<p>
  <img src="images/fit-redeemer.webp" alt="A Redeemer's manned and remote turrets lit up, Heritage" width="49%">
  <img src="images/fit-nova.webp" alt="A Nova tank and its main cannon, Industrial" width="49%">
</p>

Parts inside the hull, like the power plant and quantum drive, show through it.

![A Liberator's power plant and quantum drive, then its POWER and SHIP pages](images/fit-liberator.webp)

- Each part shows how it compares with the one fitted, and the totals track against stock: DPS, shield HP, power, EM, IR and CS.
- **POWER:** the pip budget, cooling, and signatures for the whole build, in SCM or NAV.
- **SHIP:** weapons, defense, hull, flight, quantum and thrusters, plus mining numbers on mining ships.
- **COMPARE** up to four loadouts side by side, with the best in each row lit.
- Save a loadout per ship, send the parts you still need to **Shopping**, and it fits them for you once they're bought.
- **Share** a loadout: **SHARE** makes a link, **SEND** gives it straight to a friend, and **IMPORT** adds a shared loadout to your hangar. Loadouts posted in the AuxHUD Discord have an **Add to my hangar** button.

### Crew board

Find people to fly with. Search pilot cards by what they fly and when they fly, sort by shared flying hours, and send a crew request. A request goes through the AuxHUD service, so your friend code is only shared when the other player accepts. Your own card is off until you switch it on in **Systems → Pilot → Account** (needs an AuxHUD account). Prove your game handle is yours with **VERIFY** in **Systems → Pilot → Account**, and other players see **VERIFIED** next to it.

![Crew board](images/crew-board-industrial.gif)

### Market

Buy and sell items with other players. Open a shop and list items with a price, stock, condition and where you can deliver, or browse everyone else's. An order holds the items for up to 24 hours while the seller answers, and messages sort out the meetup. Save listings and set price alerts. The trade itself happens in game, in aUEC; AuxHUD never handles money.

![Market](images/market-industrial.webp)

### Services

Hire players for a job, or get hired: escort, hauling, medical rescue, mining, taxi and more. **HIRE** lists pilots offering work, **CONTRACTS** are jobs that need several pilots, and **FOR WORK** lists pilots looking for work. Switch on **ON DUTY** when you are free. Both sides leave a star rating when the job is done.

![Services](images/services-milspec.webp)

### Orgs

One place for your org, in the Ready Room and on the MFD while you fly. Make an org or join one with a code; you can be in up to three.

- **People and chat:** your own ranks, a chat for everyone, one for officers, private chats, a notice board and who's on.
- **Shared storage:** offer things from your inventory. They stay yours until you hand them over.
- **Orders:** post what the org needs or wants made. Everyone sees who is bringing what and what is still missing.
- **Blueprints:** see who in the org can make what. Sharing yours is off until you switch it on.
- **Muster:** plan an op, and the AuxHUD bot posts it in your org's Discord server, where people pick a seat or bring a ship.

### Inventory

Every item you own and where it is. The list fills in from the game log as you play: what you wear, and what is in each station's storage and each ship. Search it all at once, and add, move or fix items by hand.

![Inventory, Industrial](images/inventory-industrial.webp)

- **Materials:** every batch you have, by quality, amount and place. **I MADE THIS** works out the quality of what you crafted.
- **ON ME:** see yourself in the gear you have on, and tap a piece to open it.
- **SCAN:** move the mouse over the boxes in a storage, and AuxHUD reads each name and number. Nothing is saved until you say so.

### Crew notepad

Draw and write on up to eight pages. In a party, everyone works on the same **CREW PAD** live, each in their own color. **MY NOTES** stays on your PC. You can also open the pad on the MFD, in the OPS panel, or in a window over the game.

### Careers and Trials

Your profile is a banner that moves. Every career has its own cloth, patch and border, and trials add scenes, lettering and medals on top.

<p>
  <img src="images/profile-banners.webp" alt="Animated profile banners: Outlaw, Hauler and Trader at level 30" width="49%">
  <img src="images/profile-banners-2.webp" alt="Animated profile banners: Security, Industry and Medic at level 30" width="49%">
</p>

- **Careers:** contracts, trade runs, mined or salvaged loads, jobs and market sales earn XP in seven careers: Outlaw, Trader, Security, Medic, Hauler, Industry and Crew. Every 5 levels is a new rank with its own patch and banner, and the borders move at level 30. Other pilots see your rank, patch and lettering next to your callsign.
- **Trials:** more than 40 hard one-time challenges that AuxHUD tracks while you fly, a few of them secret. For example, cut your engines at 5,000 m, restart them below 300 m and land. Many of them unlock something to wear: a moving scene behind your banner, special lettering for your callsign, or a medal. You can wear up to four medals.
- **Weekly runs:** three jobs with an extra rule and one stunt, new every Monday at 00:00 UTC.

![Trials](images/trials-heritage.webp)

Market, Services, Orgs, Careers and Trials need a free AuxHUD account. Sign in from **Systems → Pilot → Account**, with Discord or with your game handle and a password.

### Pilot log

Your career in one page: flight hours, landings, quantum jumps and ships flown, hours per ship, and 19 ribbons with the date you earned each one.

**SUMMARY** turns tonight, this week or all time into a card drawn in your cockpit's style. Add your missions, or your ship kills, ships lost and times downed. Copy it as text, save it as a picture, or send it to the AuxHUD Discord (switch that on first in **Systems → Pilot → Account**).

<p>
  <img src="images/summary-industrial.webp" alt="Pilot log summary, Industrial" width="32%">
  <img src="images/summary-milspec.webp" alt="Pilot log summary, Mil-Spec" width="32%">
  <img src="images/summary-heritage.webp" alt="Pilot log summary, Heritage" width="32%">
</p>

<p>
  <img src="images/pilot-log-milspec.webp" alt="Pilot log, Mil-Spec" width="49%">
  <img src="images/pilot-log-industrial.webp" alt="Pilot log, Industrial" width="49%">
</p>

### Star map

Every named place in a system, from your own game files. Tap a planet and the map flies to it. **FIND** shows where to buy an item, sell a commodity, refine, repair, refuel or get medical help. It marks where you are, shows the route you set and where your party is, and can draw your recent quantum trips. Planets and moons show their real surface, and stations their real 3D models with hangar doors, rings and company logos. Press **GO CLOSER** to fly down to one, and drag to turn it. Up close, a station's outside landing pads are marked with their number and size, and **NEXT PAD** turns the station to show you each one. All of it is read from your own game files.

![Star map flying to Hurston and Arial](images/star-map-industrial.gif)

<p>
  <img src="images/star-map-planet-milspec.webp" alt="Flying down to microTech's real surface, Mil-Spec" width="49%">
  <img src="images/star-map-station-milspec.webp" alt="A real station model on the star map, Mil-Spec" width="49%">
</p>

### Zone maps

**ZONES** has maps of Ruin Station, Checkmate, Orbituary, the Executive Hangar, the Supervisor Outpost and the Tactical Strike Group base. Tap a room, a door or a marker to see what it is. A locked door tells you which key it needs and the nearest place to get one.

![Zone maps: the way to a comp board in Ruin Station](images/zones-milspec.webp)

- **Routes:** pick where you're coming in, the keys you already have and where you want to go. AuxHUD gives you the way there step by step. **SEVERAL STOPS** plans one run through more than one.
- **Getting around:** the maps show stairs, ladders, vents, spots you can climb and drops you can't climb back up. Zoom in for landmarks, or search for them with **FIND**.

The maps are made from the game files, and we haven't walked every hallway in the game yet. If something doesn't match, tell us in **Systems → Pilot → Help**.

### Trade desk

The best cargo runs for your ship's hold and your funds, with the reason a run stops where it does (hold full, stock, demand or funds). It also has a price board for each commodity, and your own runs and profit per hour read from the game log. **SHOW ON STAR MAP** draws the route. **HISTORY** shows a price over 30 or 90 days, and **PRICE WATCH** tells you when a price crosses the line you set.

![Trade desk](images/trade-industrial.webp)

### Mining desk

Where to mine each ore, how it behaves under the laser, and what it sells for. Track your refinery jobs, with a countdown, an alarm on your phone, and a **crew split** of the payout that you can copy for Discord or send to your party.

<p>
  <img src="images/mining-milspec.webp" alt="Mining desk, ore sheet" width="49%">
  <img src="images/mining-crew-split-industrial.webp" alt="Mining desk, crew split" width="49%">
</p>

### Blueprints

Every crafting blueprint, with the game's description, what each material's quality does to the item, where to mine the material, and which missions give the blueprint. Blueprints you receive in game are ticked off from your game log, and you can mark ones the log missed. After a game update it asks if there was a wipe, and you can undo your answer.

![Blueprints](images/blueprints-industrial.webp)

### Executive Hangar

The Executive Hangar's door lights, a countdown to the next open or close, and the coming cycles in your local time. The timing comes from a community tracker, and you can correct it in game with **SYNC**. **MAP** opens the hangar's map.

![Executive Hangar timer](images/exec-hangar-industrial.webp)

### And more

- **Missions:** plan a mission, follow game contracts as they happen, and split the pay by shares, percent or fixed amounts.
- **Earnings:** aUEC per hour by ship and by activity.
- **Records** and **Replay:** a service record for each ship, and any Black Box flight played back, or two side by side.
- **Shopping:** browse every item sold in shops with prices, pick the shops with the fewest stops or the lowest cost, and share a squad cart with your party. Items you buy in game tick themselves off.
- **Patch:** after a game update, AuxHUD compares the new build with the last one and tells you what changed for you, such as a keybind that lost its key, or new numbers on a ship you fly.
- **Stream:** overlays for OBS on the PC: flight, health, crew, deaths, earnings, ship record, a session recap and a live strip chart.

<p>
  <img src="images/patch-day-milspec.webp" alt="Patch check" width="49%">
  <img src="images/stream-overlays-industrial.webp" alt="Stream overlays" width="49%">
</p>
<p>
  <img src="images/replay-milspec.webp" alt="Flight replay" width="49%">
  <img src="images/records-industrial.webp" alt="Service records" width="49%">
</p>

## Logs and records

- **Logbook:** where you are, your quantum jumps, missions, blueprints and play time, read from the game log.
- **Manifest:** cargo orders from the kiosks and the freight lift.
- **Black Box:** a flight recorder with strip-chart lanes, an event tape and CSV export.

<p>
  <img src="images/logbook-industrial.webp" alt="Logbook" width="49%">
  <img src="images/black-box-milspec.webp" alt="Black Box" width="49%">
</p>

## Party and friends

Fly with friends who also run AuxHUD, and keep an eye on each other from the **PARTY** page.

![Party crew page](images/party-industrial.webp)

1. On the PC, open **PARTY → FRIENDS & SETUP**, switch on **Party link** (it starts off) and set your callsign.
2. Share your friend code (`FRD-…`) with a friend and enter theirs, or meet them on the [crew board](#crew-board). Once you have both accepted, the friend shows in your list as OFFLINE, ONLINE, IN GAME or IN PARTY.
3. Choose **HOST PARTY**, then **INVITE** a friend, or ask to **JOIN** a friend's party. The host always decides who gets in, including friends of other crewmates.

Before your first party, AuxHUD shows you what your party will see about you and asks if that's OK. Until you say yes, nothing from your game is shared. If that list ever changes, it asks again.

A chime and a vibration go off when a crewmate goes down, and you can see how long they have been down and who is near them. Their card also says who is hurt and where, like T3: LEFT LEG. Tap a crew card to open that person's **crew file**. The host can split the crew into up to eight **squads**, pick a lead for each and give people jobs for the night. Crewmates can send each other **crew signals** (and make up to six of their own), share mission plans, pay splits and loadouts, and fill a **squad cart** together.

<p>
  <img src="images/friends-industrial.webp" alt="Friends list" width="49%">
  <img src="images/notices-milspec.webp" alt="Notices" width="49%">
</p>

Requests and invites arrive at the bell in the top bar, on every screen.

What a party shares, only with the crew in it:

- **You:** callsign, friend code, health, injuries, downed or dead state, oxygen, heart rate, temperature, radiation, food, water, how drunk you are and your crime stat.
- **Your ship:** which one, your seat, shields, hull, fuel and whether you've landed.
- **Where you are:** your place, your quantum route, and whether you're in the game or at the menu.
- **What you're doing:** your tracked contract and your part in crew trials.
- **What you send yourself:** crew signals, notes on the crew pad, plans, splits, carts and loadouts. What you wear and what's fitted to your ship only go out if you switch on **SHARE KIT**.

Friends see only whether you are online, in game or in a party (or nothing, with **APPEAR OFFLINE**). Hubs connect to each other directly: the host's hub asks your router to open one party port (47123 by default), or connects by hole punching. The public Hyperswarm network is used only to find each other. No AuxHUD server is involved in the link, and the PCs in a party can see each other's internet address. Your friends list stays on your PC.

## More than one screen

- **Tablets, phones and touch laptops:** the Android app or any modern browser. Layouts fit every size, from a phone to a tablet in either orientation to an ultra-wide touch bar. Phones stack the panels in one scrolling column.
- **Several screens at once**, kept in sync. Each one has its own layout and can follow the others' MFD page and layout.
- **A second PC as a screen:** the Windows app finds the hub on your network and opens the cockpit full screen. A borderless window has a grip at each end of the status bar for dragging.
- **Set for each screen:** a dimmer from DAY down to NIGHT, and text and keys in S, M, L or XL, in **Systems → This screen → Look**.
- **Away pager (Android):** a notification on your phone a minute before you arrive from quantum (5.0), when you arrive, when a crewmate goes down or when a timer ends, even with AuxHUD in the background.

<p>
  <img src="images/tablet-industrial.webp" alt="Small tablet, landscape" width="62%">
  <img src="images/phone-industrial.webp" alt="Phone, Industrial" width="17%">
  <img src="images/phone-milspec.webp" alt="Phone, Mil-Spec" width="17%">
</p>

## In-game overlay and OPS panel

Both draw over the game on the gaming PC. They need the game in **Borderless**, and they never hook into it.

- **Overlay bar:** server and shard, crime stat, party lamp, clock and FPS, toggled with **Insert**. More readouts are in **Systems → Game → Overlay**: frame times, GPU, video memory, ping, packet loss and server FPS. These numbers come from the game on 5.0, so turn on **Game Telemetry Debug Info** in the game's options.
- **OPS panel:** press **F3** to read and answer messages, see your crew, send crew signals and work your jobs and orders. There is a tab for the crew notepad too. **F3** or **ESC** gives the keyboard back to the game.
- **OPS cards:** a card slides in for job offers, orders, messages, invites and a crewmate going down. Hold **8** to accept, or press **Delete** for later. You can change the keys or switch the cards off.

<p>
  <img src="images/ops-panel-industrial.webp" alt="OPS panel, messages, Industrial" width="40%">
  <img src="images/ops-crew-milspec.webp" alt="OPS panel, crew, Mil-Spec" width="40%">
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

The Windows files are code-signed. Windows SmartScreen may still warn about a new version. If it does, choose **More info**, then **Run anyway**.

The first time it runs on the PC, a short setup walks you through the game link, pairing a screen, the network check and Keys mode. You can open it again on the PC with the **SETUP** key in **Systems → Game**.

## Set up Star Citizen telemetry

AuxHUD reads the game's local telemetry service, which is off by default.

1. In AuxHUD on the PC, open **Systems → Game → Link** and run **Game setup check**. It finds your install and can fix the settings for you. Then fully close the RSI Launcher and start the game again.
2. In the game's options, select **Game Telemetry Passphrase** to copy it. Star Citizen 5.0 sends nothing to other apps without it.
3. Back in **Systems → Game → Link**, press **PASTE**.

You only do this once, unless you make a new passphrase in the game. The passphrase stays on your PC. To control the ship from your screens, also turn on **Game Telemetry Actions** in the game's options.

To do step 1 by hand, add these lines to `StarCitizen\LIVE\user.cfg`:

```
grpc.client.server.enabled = 1
grpc.client.server.port = 2942
server.game.telemetry.enabled = 1
server.game.telemetry.trigger.actions.enabled = 1
```

The last line lets your screens control the ship in Game API mode. Leave it out if you only want readouts.

Then run this once in PowerShell, and fully close the RSI Launcher before starting the game again:

```powershell
setx GRPC_CLIENT_SERVER_ENABLED true
```

AuxHUD finds the game wherever the RSI Launcher installed it, on any drive. If it still can't, set the location under **Telemetry source** in **Systems → Game → Link**; the NO SIGNAL message says what is wrong. **Find LIVE** and **Find PTU** switch between your two copies of the game.

## Connect a tablet or phone

1. Start AuxHUD on the PC. It runs in the system tray and opens the cockpit on the PC.
2. On the tablet, open the Android app (it finds the PC by itself), or open the address AuxHUD shows in a browser, for example `http://192.168.1.20:8420`.
3. Pair once: on the PC choose **Pair a device…** in the tray menu, then scan the QR code or type the 6-digit code on the tablet.

Paired devices are listed under **Systems → Screens → Paired**, where you can rename them, make them view-only or remove them. If Windows is keeping your screens out, the pairing window on the PC says so and opens the right Windows setting.

### Encrypted link

The first time it runs, the hub on your PC makes its own security certificate. Screens that use the **Android app**, or the **Windows app** on a second PC, then talk to the hub over an encrypted link, so nobody else on your network can read or change what passes between them.

- **Locked to your PC.** When the app pairs (or scans the hub's QR code), it remembers that hub's certificate. If a different machine ever answers at that address, the app refuses to connect and shows **HUB IDENTITY CHANGED** instead of sending anything. If you moved AuxHUD to a new PC or deleted its data folder, scan the hub's QR code again, or choose **Pair again** to start fresh with a new code.
- **Web browsers** (iPad, iPhone, any browser) keep working on the plain home-network link, so you never see browser security warnings. Pairing still protects them.
- **Systems → Screens → Paired** marks each screen **Sealed** (encrypted app) or **Open** (web browser). Switch on **Encrypted screens only** at the PC to turn away Open screens. A screen that is turned away is told why.

## Ship controls

The **CTRL** key in the bottom bar sets how your screens control the ship:

- **Game API:** on 5.0, AuxHUD uses the game's own control interface. A few things the game leaves out (power pips, weapon groups, salvage beams, countermeasures, chat, a few on-foot keys) are pressed as your own keys, if **Allow key mode on this hub** is on in **Systems → Game → Controls** (it is for new installs).
- **Keys:** AuxHUD presses your own keybinds for everything. It uses the same **Allow key mode on this hub** switch.
- **Off:** screens only show information.

![Keys mode](images/keys-milspec.webp)

- AuxHUD reads the game's default keys and your own changes, and notices when you change them in game.
- Keys are only sent while Star Citizen is the active window. **Bring game to front for key presses** puts the game back in front first, and **Give focus back after the press** returns you to the window you were in.
- Switches check the ship's state first, so "gear down" does nothing if the gear is already down.
- Weapons fire is never sent. Self destruct and eject sit under guarded covers.

## Privacy: what goes online

Only devices you pair can connect, and only on your home network. There is no remote access from outside your home. These are the main parts. **Systems → Pilot → Privacy** has the full list of what leaves your PC, and why:

| Part | What it does | Starts |
| --- | --- | --- |
| Update check | Asks GitHub for the newest AuxHUD release. Sends only the app version. | On |
| Team notices | Asks the AuxHUD service for news from the AuxHUD team, such as a fix or a pause. Nothing about you is sent. | On |
| Prices | Downloads public price lists (items, shops, commodities, ship holds) at most twice a day, and a price's history when you open it. A price watch checks every 30 minutes. Nothing about you is sent. | On |
| Executive Hangar timing | Downloads the community tracker's timing twice a day. Nothing about you is sent. | On |
| Party and friends | Hub-to-hub links with the friends you add (see above). | Off until you switch it on. If you already used it, it stays on |
| Announcer callsigns | Downloads the announcer's voice once (about 115 MB), so it can say your friends' callsigns. Speech is made on your PC. | On, once Party is on and you have a friend or crewmate |
| AuxHUD account | Optional sign-in on the PC, with Discord or your game handle. Needed for the crew board, market, services, orgs, careers, trials, loadout links and Discord posts. | Off until you sign in |
| Market and Services | Your shop, ads, orders, jobs and messages, through the AuxHUD service. Messages are not end-to-end encrypted; the AuxHUD team reads one only if it is reported. | Off until you open a shop, order or post |
| Careers and Trials | Your callsign, what you wear, and the results of trials you finish, through the AuxHUD service. | On once you sign in; switches in **Systems → Pilot → Account** |
| Orgs | Your org's chats, storage, orders and ops, and what you choose to share, through the AuxHUD service. | Off until you make or join an org |
| Games leaderboard | Your callsign and best scores in the MFD games. | On once you sign in |
| Crew board | Your pilot card and crew requests, through the AuxHUD service. | Off until you switch it on |
| Discord posts | A pilot log summary or a loadout, only when you press Send or Post. | Off until you switch it on |

![Systems, the Privacy page](images/privacy-milspec.webp)

## Updates

When a new version is out, the tray menu says so, **CHECK** in Systems lists it, and the bell on every screen shows it. In the Windows app and the Android app, the download key in **Systems → Hub → Software** gets it and installs it for you. On other devices the key opens the download page. The check can be switched off on the PC.

![Update notice](images/update-industrial.webp)

## What the game reports

This is for Star Citizen 5.0. Anything the game does not send shows as unavailable.

| Data | Source |
| --- | --- |
| Speed, G-force, altitude, vertical speed, heading | Live telemetry |
| Fuel, boost, countermeasures, weapon groups | Live telemetry |
| Flight assists, gear, lights, doors, power and warning lamps | Live telemetry |
| Hull, shield levels, flight mode (SCM / NAV) | Live telemetry |
| Health, oxygen, aUEC, seat and crew role | Live telemetry |
| Tracked contract, crime stat, armistice zone, jurisdiction | Live telemetry |
| Game and server performance | Live telemetry, with Game Telemetry Debug Info on |
| Quantum drive state, spool, calibration and time left | Live telemetry |
| Injuries | Game log and live telemetry |
| Location | Live telemetry and the game log |
| Quantum trips, missions, blueprints received, kiosk orders, play time | Game log |
| Ships, items, loadouts, blueprints, ores, the star map, ship, planet and station models, Heritage sounds | Your own game files, read when needed (never shipped with AuxHUD) |
| Prices | Player-reported price lists (see Privacy) |
| Power pip levels | Set in AuxHUD per ship (the game does not report them) |
| Signatures, radar contacts, missile count, gun ammo | Not reported by the game |

## Troubleshooting

- **The game asks for a passphrase**, or the link stopped after you made a new one: copy **Game Telemetry Passphrase** in the game's options again and press **PASTE** in **Systems → Game → Link**.
- **"Waiting for the game"** or **NO SIGNAL**: run **Game setup check** in **Systems → Game → Link**, make sure the launcher was fully closed after `setx`, and restart the game.
- **HUB IDENTITY CHANGED** on a tablet or phone: the hub answering is not the one the app paired with (for example a new PC, or the hub's data folder was deleted). Scan the hub's QR code again (**Pair a device…** in the tray menu), or choose **Pair again** on the tablet.
- **Tablet can't find the PC**: both must be on the same Wi-Fi or network, and AuxHUD must be allowed through the firewall (the pairing window on the PC shows **SCREENS BLOCKED** when it isn't). You can also type the PC's address shown in the tray menu. A second PC used as a screen keeps a connection log: **Open connection log** in its tray menu.
- **"The server port is already in use"**: another copy of AuxHUD is running. Close it, then choose **Restart server** in the tray menu.
- **Keys do nothing**: check that **CTRL** is not on Off. **Allow key mode on this hub** must be on at the PC (**Systems → Game → Controls**) and Star Citizen must be the active window (or switch on **Bring game to front for key presses**).
- **Friends can't reach your party**: the link lamps under **PARTY → FRIENDS & SETUP** show DIRECT, PUNCHED or NO LINK. If your router does not open the port by itself, forward TCP port 47123 to the PC by hand, or let a friend with a direct link host.
- Settings, layouts, loadouts and flight logs are kept in `%APPDATA%\AuxHUD\data`. The installer and the portable app share them. Uninstalling keeps them.
- Still stuck? Write to the AuxHUD team from **Systems → Pilot → Help**, or ask on [Discord](https://discord.gg/6G2VhpkDn7).

## Known limitations

- The hub runs on Windows only, because it must run next to the game. The screens work on any device with a modern browser.
- Some data is not provided by the game yet (see the table above). AuxHUD shows it as unavailable rather than guessing.
- Prices are reported by players and can be out of date. Each list shows its date.
- The MINE page and Fitting's sustained DPS use community rules, not numbers from the game. Both say so on screen.

## License and disclaimer

AuxHUD is proprietary software, free to download and use under the [AuxHUD license](LICENSE). It includes open-source components listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

AuxHUD is an unofficial fan-made tool. It is not affiliated with, endorsed by, or reviewed by Cloud Imperium Games. Star Citizen® is a registered trademark of Cloud Imperium Rights LLC. AuxHUD uses only the game's official local telemetry, its local game files and key presses you could make yourself. It does not read game memory, and no game files, models or sounds ship with it.
