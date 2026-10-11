<html><head></head><body><h1>How It Works (GTA V)</h1>
<p>GTA V support uses the same two-program design as GTA IV: a plugin inside the game talks to the Android app over a local network socket. The app is the same GTC app. The plugin is a different one, and it gets at the game in a different way.</p>
<ul>
<li><strong>ThorBridgeV.asi</strong>, a 64-bit plugin that runs inside GTA V on the top screen.</li>
<li><strong>Script Hook V</strong>, a third-party library by Alexander Blade that the plugin uses to call the game's scripting functions. It is not part of this project and is not bundled with it.</li>
<li><strong>GTC</strong>, the Android app that draws the HUD on the bottom screen.</li>
</ul>
<pre><code>Top screen                                   Bottom screen
GameHub Lite → Wine → GTA5.exe               GTC app (HudActivity)
                        │                          ▲
              dinput8.dll (ASI Loader)             │ state, 20×/sec
                        │                          │ weapons, stations when they change
                 ThorBridgeV.asi ── TCP 127.0.0.1:47801 ──┘
                        │          ◄── commands (radio, weapon)
                 ScriptHookV.dll
          (runs the plugin's script, calls natives)
</code></pre>
<p>GTA V support is <strong>experimental</strong> and <strong>story mode only</strong>.</p>
<h2>How it differs from GTA IV</h2>

  | GTA IV (asi/) | GTA V (asi-v/)
-- | -- | --
Plugin | ThorBridge.asi, 32-bit | ThorBridgeV.asi, 64-bit
Reaching the game | Finds functions in the exe by byte pattern and calls natives directly | Calls natives through Script Hook V
Slot on the game thread | Rewrites one call so its code runs every frame | Script Hook V runs the plugin's script; nothing in the game is rewritten
Game versions | Complete Edition 1.2.0.59 only | Whatever your Script Hook V release supports
Sample rate | Every frame | 25 times a second
Accent colours | Follow the episode | Follow the character you are playing


<p>Commands are refused, with a reason in the <code>ack</code>, while online, not in game, switching character or in a cutscene. A command that waited more than two seconds (the game was paused or loading) is dropped instead of being run late.</p>
<h2>7. The app</h2>
<p><strong>Picking the layout.</strong> Every connection starts with a <code>hello</code> line. If it says <code>"game":"v"</code>, the app shows the GTA V screen (<code>ui/v/</code>); otherwise it shows the GTA IV screen. When the game on the other end changes, the app clears everything it had cached and shows the setup screen until frames from the new game arrive.</p>
<p><strong>Full-screen notices</strong> replace the HUD when there is nothing live to show:</p>
<ul>
<li>Script Hook V missing or not usable, with the reason.</li>
<li>GTA Online.</li>
<li>Paused or stalled: the character's name and the game version.</li>
<li>Switching character.</li>
</ul>
<h3>Live HUD layout</h3>
<ul>
<li><strong>On foot:</strong> a 2×2 grid of cash, weapon (name and clip/total), vehicle and radio, with health, armour and special ability bars underneath.</li>
<li><strong>In a vehicle:</strong> three columns (cash and radio, weapon, vehicle with mph), then a full-width <strong>radio picker</strong> you can tap to change station, then the bars with engine health added.</li>
<li><strong>Character colours:</strong> the accent follows who you are playing: blue for Michael, green for Franklin, orange for Trevor, neutral for anyone else. The cash card's title names the character.</li>
<li><strong>Tags</strong> under the title appear for mission, cutscene, animal form and special ability active.</li>
</ul>
<p>A few details:</p>
<ul>
<li>The wanted display has five stars, not six.</li>
<li>The health bar runs from 100 to the character's maximum, because GTA V characters are alive from 100 upwards.</li>
<li>The special ability bar has two positions: full when the ability is ready or running, empty while it recharges. The game doesn't give scripts the meter's level.</li>
<li>The vehicle card shows the vehicle class, and altitude in feet for aircraft. Bicycles get no engine bar, and vehicles without a radio show "no radio" and no picker.</li>
<li>The picker is drawn from the station list the plugin sent, and the playing station is matched by name. Station order differs between game builds, so nothing relies on a station's number.</li>
<li>Cash and the special bar are hidden for non-protagonists.</li>
<li>Vehicle speed is converted from m/s to mph.</li>
<li>The HUD scrolls vertically if it doesn't fit.</li>
</ul>
<h2>Known limitations</h2>
<ul>
<li><strong>Experimental.</strong> Tested on an AYN Thor with GameHub Lite, GTA V 1.0.3751.0 and Script Hook V v3889.0.</li>
<li><strong>Tied to Script Hook V.</strong> It only runs on game builds its release supports. If Script Hook V loads but does not start the plugin's script, the HUD stays on WAITING; <code>ScriptHookV.log</code> next to <code>GTA5.exe</code> says why.</li>
<li><strong>No weapon picker yet.</strong> The <code>set_weapon</code> command works and the plugin publishes the owned-weapons list, but there is no picker UI. The app's command sender also takes a 32-bit signed number, which is too small for some weapon hashes.</li>
<li><strong>No special ability level.</strong> Only ready, active and charging are available.</li>
<li><strong>No character switching from the bottom screen.</strong> The game's own scripts run a switch, and forcing one from outside risks breaking missions and saves.</li>
<li><strong>Weapons outside the plugin's table</strong> show up as a raw hash when equipped and are missing from the owned list. Adding one means adding its name to <code>asi-v/src/weapons.h</code> and <code>ui/v/VWeapons.kt</code>.</li>
</ul>
<p>Unlike the GTA IV plugin, a plain local build works as is:</p>
<pre><code>cd asi-v
./build.sh
</code></pre></body></html>