# Grand Theft Companion

**GTC** puts a live GTA IV HUD on the AYN Thor's bottom screen while the game plays on the top screen.

It shows your money, health, armour, wanted level, weapon and ammo, vehicle speed and engine health, and the radio station. The bottom screen is also a controller: while you're driving, tap a station to change the radio.

## What you need

- An **AYN Thor**, or another Android 13+ device with a second display.
- **GTA IV: The Complete Edition 1.2.0.59**, your own legitimately purchased copy. The game is not included and must not be redistributed with this project.
- **GameHub Lite**, or another Winlator-family launcher that lets you set per-game environment variables (Winlator, Winlator Cmod, GameNative).
- **Ultimate ASI Loader** by ThirteenAG (32-bit `dinput8.dll`).
- The **GTC app** and **ThorBridge.asi** from the [[latest release](https://github.com/BrianJr03/GrandTheftCompanion/releases/latest)](https://github.com/BrianJr03/GrandTheftCompanion/releases/latest).

## Quick start

1. Install the GTC APK on the Thor.
2. Copy `ThorBridge.asi` and `dinput8.dll` into your GTA IV folder, next to `GTAIV.exe`. If a `dinput8.dll` from another mod (such as FusionFix) is already there, leave it in place.
3. In your launcher, open GTA IV's settings and add the environment variable `WINEDLLOVERRIDES` with the value `dinput8=n,b`.
4. Launch GTA IV and load a save.
5. Open GTC. It opens on the bottom screen and connects to the game automatically.

The [[README](https://github.com/BrianJr03/GrandTheftCompanion#readme)](https://github.com/BrianJr03/GrandTheftCompanion#readme) has full install steps, including how to find your game folder and copy the files with `adb`.

## Pages

- [[How It Works]]: how the plugin and the app work together, from game startup to the HUD on screen.

## Status

Tested on an AYN Thor with GameHub Lite and GTA IV: The Complete Edition 1.2.0.59, including The Lost and Damned and The Ballad of Gay Tony. Other devices, launchers and game versions are untested. If you try one, please open an issue with the results and your `ThorBridge.log`.

## License

GPL-3.0-or-later. See [[LICENSE](https://github.com/BrianJr03/GrandTheftCompanion/blob/main/LICENSE)](https://github.com/BrianJr03/GrandTheftCompanion/blob/main/LICENSE) and [[LEGAL.md](https://github.com/BrianJr03/GrandTheftCompanion/blob/main/LEGAL.md)](https://github.com/BrianJr03/GrandTheftCompanion/blob/main/LEGAL.md).
