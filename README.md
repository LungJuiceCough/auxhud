# AuxHUD

**Your tablet, wired into the cockpit.**

AuxHUD turns a tablet, phone or spare monitor into touch-screen cockpit displays and switch panels for Star Citizen. A small hub app on your gaming PC reads the game's own local telemetry and serves the screens to your devices over your home Wi-Fi, so the panel beside your HOTAS reads and works like part of the ship.

[**Download the latest release**](https://github.com/LungJuiceCough/auxhud/releases/latest) · [Website](https://auxhud.com) · [Discord](https://discord.gg/6G2VhpkDn7)

![AuxHUD cockpit in the Mil-Spec style](images/hud-milspec.png)

## Features

- **Cockpit HUD** built around a multi-function display with pages for power, shields, weapons, quantum travel and ship status. Page keys light amber or red when a system reports a fault.
- **Real-feeling controls:** breaker paddles, guarded switches, gear handles, rocker switches, rotary knobs, throttle levers, gauges, counters and annunciator panels, with switch sounds and vibration.
- **Cockpit styles** that change the whole look, not just the colours: Industrial (rugged, amber CRT) and Mil-Spec (military avionics), plus Civil, Flagship and Utility in an earlier form.
- **Layouts per activity:** Flight, Combat, Mining, Salvage, Travel and Custom. Arrange mode lets you add, move and resize any control.
- **Ship controls** through your own Star Citizen keybinds (Keys mode). Weapons fire is never sent.
- **Logbook** of places, quantum jumps and play time; **Manifest** for cargo orders; **Black Box** flight recorder with CSV export; audible alerts for overspeed, low fuel, gear and pull-up warnings.
- **Several screens at once**, kept in sync, each with its own layout.
- **Private by design:** only devices you pair can connect, and only on your home network. Nothing is sent to the internet.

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

## Ship controls (Keys mode)

Star Citizen 4.10 has no official control interface for outside apps, so AuxHUD can press your own keybinds instead. Turn it on at the PC in **Systems → Keys**, then pick **Keys** with the **CTRL** key in the bottom bar.

- Keys are only sent while Star Citizen is the active window.
- Switches check the ship's state first, so "gear down" does nothing if the gear is already down.
- Weapons fire is never sent. Self destruct and eject sit under guarded covers.

## What the game reports

| Data | Source |
| --- | --- |
| Speed, G-force, altitude, vertical speed, heading | Live telemetry |
| Fuel, boost, countermeasures, weapon groups | Live telemetry |
| Flight assists, gear, lights, doors, power and warning lamps | Live telemetry |
| Health, oxygen, aUEC, seat and crew role | Live telemetry |
| Location, quantum routes, play time, cargo orders | Game log |
| Power pip levels | Set in AuxHUD per ship (the game does not report them) |
| Hull, shields, master mode | Ready in AuxHUD; not reported by the game in 4.10 |
| Signatures, radar contacts, missiles | Not reported by the game |

## Troubleshooting

- **"Waiting for the game"**: run **Systems → Game setup check**, make sure the launcher was fully closed after `setx`, and restart the game.
- **Tablet can't find the PC**: both must be on the same Wi-Fi or network, the Windows network must be set to *Private*, and AuxHUD must be allowed through the firewall. You can also type the PC's address shown in the tray menu.
- **"The server port is already in use"**: another copy of AuxHUD is running. Close it, then choose **Restart server** in the tray menu.
- **Keys do nothing**: Keys mode must be allowed on the PC (**Systems → Keys**) and Star Citizen must be the active window.
- Settings, layouts and flight logs are kept in `%APPDATA%\AuxHUD\data`. The installer and the portable app share them. Uninstalling keeps them.

## Known limitations

- Windows only for the hub (it must run next to the game). Displays work on any device with a modern browser.
- Some data is not provided by the game yet (see the table above); AuxHUD shows it as unavailable rather than guessing.
- The Windows downloads are not code-signed yet.

## Licence and disclaimer

AuxHUD is proprietary software, free to download and use under the [AuxHUD licence](LICENSE). It includes open-source components listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

AuxHUD is an unofficial fan-made tool. It is not affiliated with, endorsed by, or reviewed by Cloud Imperium Games. Star Citizen® is a registered trademark of Cloud Imperium Rights LLC. AuxHUD uses only the game's official local telemetry, its local settings files and key presses you could make yourself; it does not read game memory or modify the game.
