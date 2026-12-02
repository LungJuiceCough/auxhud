# AuxHUD

**Your tablet, wired into the cockpit.**

AuxHUD turns a tablet, phone or spare monitor into touch-screen cockpit displays and switch panels for Star Citizen. A small hub app on your gaming PC reads the game's own local telemetry and serves the screens to your devices over your home Wi-Fi, so the panel beside your HOTAS reads and works like part of the ship.

[**Download the latest release**](https://github.com/LungJuiceCough/auxhud/releases/latest) · [Website](https://auxhud.com) · [Discord](https://discord.gg/6G2VhpkDn7)

![AuxHUD cockpit in the Mil-Spec style](images/hud-milspec.png)

## Features

- **Cockpit HUD** built around a multi-function display with pages for power, shields, weapons, quantum travel and ship status. Page keys light amber or red when a system reports a fault.
- **Real-feeling controls:** breaker paddles, guarded switches, gear handles, rocker switches, rotary knobs, throttle levers, gauges, counters and annunciator panels, with switch sounds and vibration.
- **Cockpit styles** that change the whole look, not just the colours: Industrial (rugged, amber CRT) and Mil-Spec (military avionics).
- **Layouts per activity:** Flight, Combat, Mining, Salvage, Travel, Custom and On Foot. The layout can switch by itself when you sit down, change seat or get out. Arrange mode lets you add, move and resize any control.
- **Ship controls** through your own Star Citizen keybinds (Keys mode). Weapons fire is never sent.
- **Party and friends:** add friends with a friend code, see who is online or in game, invite them to a party and follow your crew's health, place, ship and seat. An alert sounds when a crewmate goes down.
- **Notices** for friend requests, party invites and join requests, answered with one tap from the bell in the top bar.
- **Logbook** of places, quantum jumps and play time; **Manifest** for cargo orders; **Black Box** flight recorder with CSV export; audible alerts for overspeed, low fuel, gear and pull-up warnings.
- **Several screens at once**, kept in sync, each with its own layout.
- **In-app updates:** the hub tells you when a new version is out, and the Windows and Android apps download and install it for you.
- **Private by design:** only devices you pair can connect, and only on your home network. The Android app and the Windows app talk to the hub over an [encrypted link](#encrypted-link) locked to your PC. The party link is off until you switch it on at the PC, and it shares only what is listed under [Party and friends](#party-and-friends).

![Industrial style](images/hud-industrial.png)

## Requirements

- A Windows PC running Star Citizen (the hub must run on the same PC as the game).
- A tablet, phone or second screen on the same home network: the Android app, or any modern browser (iPad, iPhone, Android, desktop).

## Install

Download from the [latest release](https://github.com/LungJuiceCough/auxhud/releases/latest):

| File | Use |
| --- | --- |
| `AuxHUD-Setup-<version>.exe` | Windows installer (recommended). Adds Start menu and desktop shortcuts and a firewall rule for home networks. |
| `AuxHUD-Portable-<version>.exe` | Windows, no install. Run it from any folder. |
| `AuxHUD-<version>.apk` | Android app (optional). Allow "install unknown apps" for your browser or file manager when asked. |
| `SHA256SUMS.txt` | Checksums. In PowerShell, `Get-FileHash .\<file>` should print the same value. |

The Windows files are not code-signed yet, so Windows SmartScreen may say "Windows protected your PC". Choose **More info**, then **Run anyway**.

When Windows Firewall asks, allow AuxHUD on **private** networks only.

## Set up Star Citizen telemetry

AuxHUD reads the game's local telemetry service, which is off by default. In AuxHUD, open **Systems → Game setup check**: it finds your install and can fix the settings for you.

To do it by hand, add these lines to `StarCitizen\LIVE\user.cfg`:

```
grpc.client.server.enabled = 1
server.game.telemetry.enabled = 1
```

then run this once in PowerShell, and fully close the RSI Launcher before starting the game again:

```powershell
setx GRPC_CLIENT_SERVER_ENABLED true
```

AuxHUD looks for the game on all drives. If it can't find it, set the location in **Systems → Telemetry source**.

## Connect a tablet or phone

1. Start AuxHUD on the PC. It runs in the system tray and opens the cockpit on the PC.
2. On the tablet, open the Android app (it finds the PC by itself), or open the address AuxHUD shows in a browser, for example `http://192.168.1.20:8420`.
3. Pair once: on the PC choose **Pair a device…** in the tray menu, then scan the QR code or type the 6-digit code on the tablet.

Paired devices are listed under **Systems → Devices**, where you can rename them, make them view-only or remove them.

![Tablet view](images/tablet-milspec.png)

## Encrypted link

The first time it runs, the hub on your PC makes its own security certificate. Screens that use the **Android app**, or the **Windows app** on a second PC, then talk to the hub over an encrypted link, so nobody else on your network can read or change what passes between them.

- **Locked to your PC.** When the app pairs (or scans the hub's QR code), it remembers that hub's certificate. If a different machine ever answers at that address, the app refuses to connect and shows **HUB IDENTITY CHANGED** instead of sending anything. If you moved AuxHUD to a new PC or deleted its data folder, scan the hub's QR code again, or choose **Pair again** to start fresh with a new code.
- **Screens already paired** switch to the encrypted link by themselves after updating; there is nothing to set up.
- **Web browsers** (iPad, iPhone, any browser) keep working on the plain home-network link, so you never see browser security warnings. Pairing still protects them.
- **Systems → Devices** marks each screen **Sealed** (encrypted app) or **Open** (web browser). Switch on **Encrypted screens only** at the PC to turn away Open screens; screens turned away are told why.

## Ship controls (Keys mode)

Star Citizen does not yet open a control interface to outside apps, so AuxHUD can press your own keybinds instead. The **API** setting on the same switch is already built in, ready for when the game opens that interface. Turn it on at the PC in **Systems → Keys**, then pick **Keys** with the **CTRL** key in the bottom bar.

- Keys are only sent while Star Citizen is the active window.
- Switches check the ship's state first, so "gear down" does nothing if the gear is already down.
- Weapons fire is never sent. Self destruct and eject sit under guarded covers.

## Party and friends

Fly with friends who also run AuxHUD and keep an eye on each other from the **PARTY** page.

![Party crew page](images/party-industrial.png)

1. On the PC, open **Systems → Party** and switch on **Party link**. Set your callsign.
2. Under **Add a friend**, share your friend code (`FRD-…`) with a friend and enter theirs. Both of you accept, and the friend shows up in your list as OFFLINE, ONLINE, IN GAME or IN PARTY.
3. Choose **HOST PARTY**, then **INVITE** a friend, or ask to **JOIN** a friend's party. The host always decides who gets in, including friends of other crewmates.

![Friends list](images/friends-industrial.png)

Requests and invites arrive at the bell in the top bar, on every screen.

![Notices](images/notices-milspec.png)

What a party shares: your callsign, health, downed or dead state, place, ship and seat, only with the crew in your party. Friends see only whether you are online, in game or in a party (or nothing, with **APPEAR OFFLINE**). Hubs connect to each other directly: the host's hub asks your router to open one party port (47123 by default) or connects through it by hole punching, and the public Hyperswarm network is used only to find each other. There are no accounts and no AuxHUD servers. Your friends list is saved on your PC; the party itself ends when the host closes it.

<img src="images/phone-party.png" alt="Party page on a phone" width="300">

## Updates

When a new version is out, the tray menu says so and a lamp lights on **Systems → Server**. In the Windows app on the PC and in the Android app, **Download** fetches it and **Install** puts it in place; on other devices the key opens the download. The check only sends the app version and can be switched off on the PC.

![Update notice](images/update-industrial.png)

## What the game reports

Some telemetry is not provided by the game yet. Once it is, AuxHUD is already built to use it right away.

| Data | Source |
| --- | --- |
| Speed, G-force, altitude, vertical speed, heading | Live telemetry |
| Fuel, boost, countermeasures, weapon groups | Live telemetry |
| Flight assists, gear, lights, doors, power and warning lamps | Live telemetry |
| Health, oxygen, aUEC, seat and crew role | Live telemetry |
| Location, quantum routes, play time, cargo orders | Game log |
| Power pip levels | Set in AuxHUD per ship (the game does not report them) |
| Hull, shields, master mode | Ready in AuxHUD; not reported by the game yet |
| Signatures, radar contacts, missiles | Not reported by the game |

## Troubleshooting

- **"Waiting for the game"**: run **Systems → Game setup check**, make sure the launcher was fully closed after `setx`, and restart the game.
- **HUB IDENTITY CHANGED** on a tablet or phone: the hub answering is not the one the app paired with (for example a new PC, or the hub's data folder was deleted). Scan the hub's QR code again (**Pair a device…** in the tray menu), or choose **Pair again** on the tablet.
- **Tablet can't find the PC**: both must be on the same Wi-Fi or network, the Windows network must be set to *Private*, and AuxHUD must be allowed through the firewall. You can also type the PC's address shown in the tray menu.
- **"The server port is already in use"**: another copy of AuxHUD is running. Close it, then choose **Restart server** in the tray menu.
- **Keys do nothing**: Keys mode must be allowed on the PC (**Systems → Keys**) and Star Citizen must be the active window.
- **Friends can't reach your party**: the link lamps on **Systems → Party** show DIRECT, PUNCHED or NO LINK. If your router does not open the port by itself, forward TCP port 47123 to the PC by hand, or let a friend with a direct link host.
- Settings, layouts and flight logs are kept in `%APPDATA%\AuxHUD\data`. The installer and the portable app share them. Uninstalling keeps them.

## Known limitations

- Windows only for the hub (it must run next to the game). Displays work on any device with a modern browser.
- Some data is not provided by the game yet (see the table above); AuxHUD shows it as unavailable rather than guessing.
- The Windows downloads are not code-signed yet.

## Licence and disclaimer

AuxHUD is proprietary software, free to download and use under the [AuxHUD licence](LICENSE). It includes open-source components listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

AuxHUD is an unofficial fan-made tool. It is not affiliated with, endorsed by, or reviewed by Cloud Imperium Games. Star Citizen® is a registered trademark of Cloud Imperium Rights LLC. AuxHUD uses only the game's official local telemetry, its local settings files and key presses you could make yourself; it does not read game memory or modify the game.
