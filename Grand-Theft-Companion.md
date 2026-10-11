**GTC** puts a live GTA HUD on the AYN Thor's bottom screen while the game plays on the top screen. It works with **GTA IV** and **GTA V** (story mode).

It shows your money, health, armour, wanted level, weapon and ammo, vehicle speed and engine health, and the radio station. The bottom screen is also a controller: while you're driving, tap a station to change the radio.

In GTA V the HUD also follows the character you are playing (Michael, Franklin or Trevor) and shows the special ability.

## What you need

For either game:

- An **AYN Thor**, or another Android 13+ device with a second display.
- **GameHub Lite**, or another Winlator-family launcher that lets you set per-game environment variables (Winlator, Winlator Cmod, GameNative).
- The **GTC app** from the [latest release](https://github.com/BrianJr03/GrandTheftCompanion/releases/latest).
- Your own legitimately purchased copy of the game. The games are not included and must not be redistributed with this project.

Then, depending on the game:

| | GTA IV | GTA V |
|---|---|---|
| Game version | The Complete Edition 1.2.0.59 | Any version your Script Hook V release supports |
| Plugin (from the latest release) | `ThorBridge.asi` | `ThorBridgeV.asi` |
| ASI loader (`dinput8.dll`) | [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases) by ThirteenAG, 32-bit | The one included with Script Hook V |
| Also needed | Nothing else | `ScriptHookV.dll` from [Script Hook V](https://www.dev-c.com/gtav/scripthookv) by Alexander Blade |

## Quick start

1. Install the GTC APK on the Thor.
2. Copy the files into your game folder, next to the game's exe:
   - **GTA IV:** `ThorBridge.asi` and `dinput8.dll`, next to `GTAIV.exe`. If a `dinput8.dll` from another mod (such as FusionFix) is already there, leave it in place.
   - **GTA V:** `ThorBridgeV.asi`, `ScriptHookV.dll` and Script Hook V's `dinput8.dll`, next to `GTA5.exe`.
3. In your launcher, open the game's settings and add the environment variable `WINEDLLOVERRIDES` with the value `dinput8=n,b`.
4. Launch the game and load a save. For GTA V, use story mode.
5. Open GTC. It opens on the bottom screen, connects to the game automatically and picks the right layout for the game that is running.

The [README](https://github.com/BrianJr03/GrandTheftCompanion#readme) has full install steps, including how to find your game folder and copy the files with `adb`.

## Pages

- [How It Works (GTA IV)](https://github.com/BrianJr03/GrandTheftCompanion/wiki/How-does-this-app-work%3F-(GTA-IV)): how the plugin and the app work together, from game startup to the HUD on screen.
- [How It Works (GTA V)](https://github.com/BrianJr03/GrandTheftCompanion/wiki/How-does-this-app-work%3F-(GTA-V)): the same walkthrough for the GTA V plugin, and how it differs.

## Status

Tested on an AYN Thor with GameHub Lite:

- **GTA IV:** The Complete Edition 1.2.0.59, including The Lost and Damned and The Ballad of Gay Tony.
- **GTA V:** version 1.0.3751.0 with Script Hook V v3889.0, story mode only. GTA V support is newer, so expect some rough edges.

Other devices, launchers and game versions are untested. If you try one, please open an issue with the results and your plugin log (`ThorBridge.log` for GTA IV, `ThorBridgeV.log` for GTA V).

## License

GPL-3.0-or-later. See [LICENSE](https://github.com/BrianJr03/GrandTheftCompanion/blob/main/LICENSE) and [LEGAL.md](https://github.com/BrianJr03/GrandTheftCompanion/blob/main/LEGAL.md).

