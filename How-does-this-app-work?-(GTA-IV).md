<html><head></head><body><h1>How It Works</h1>
<p>Grand Theft Companion (GTC) is made of two programs that talk to each other over a local network socket:</p>
<ul>
<li><strong>ThorBridge.asi</strong>, a plugin that runs inside GTA IV on the top screen.</li>
<li><strong>GTC</strong>, the Android app that draws the HUD on the bottom screen.</li>
</ul>
<pre><code>Top screen                                   Bottom screen
GameHub Lite → Wine → GTAIV.exe              GTC app (HudActivity)
                        │                          ▲
              dinput8.dll (ASI Loader)             │ state, 20×/sec
                        │                          │
                 ThorBridge.asi ── TCP 127.0.0.1:47801 ──┘
                                   ◄── commands (weapon, radio)
</code></pre>
<h2>1. Getting into the game</h2>
<p>GTA IV runs on the top screen through GameHub Lite, which uses Wine to run Windows programs on Android.</p>
<p>Ultimate ASI Loader sits next to <code>GTAIV.exe</code> as <code>dinput8.dll</code>, a DLL the game loads at startup. The <code>WINEDLLOVERRIDES=dinput8=n,b</code> setting tells Wine to use that file instead of its own copy. The loader then loads every <code>.asi</code> file it finds, including <code>ThorBridge.asi</code>.</p>
<h2>2. Plugin startup (<code>dllmain.cpp</code>, <code>probes.cpp</code>)</h2>
<p>The plugin does almost nothing inside <code>DllMain</code>, because heavy work there can deadlock the game. It hands off to a background thread, which:</p>
<ol>
<li><strong>Fingerprints the exe</strong> (CRC32, size and version number) and writes it to <code>ThorBridge.log</code>.</li>
<li><strong>Starts the network server</strong> (see section 5).</li>
<li><strong>Waits for the game to be ready.</strong> Every half second, for up to 60 seconds, it looks for a byte sequence that only appears once the exe is fully unpacked. FusionFix uses the same signal.</li>
<li><strong>Finds three things in the game's code by byte pattern:</strong>
<ul>
<li><strong><code>getNativeAddress</code></strong>: the function the game uses to look up script natives by hash. Natives are the game's own scripting functions, such as <code>GET_CHAR_HEALTH</code>, and calling them is the safe way to read and change game state.</li>
<li><strong>The pause flags</strong>: two booleans that say whether the player or a script has paused the game.</li>
<li><strong>The <code>CGameProcess</code> call site</strong>: the call the game makes once per frame.</li>
</ul>
</li>
<li><strong>Installs the per-frame hook.</strong> It rewrites that call so it runs the game's own <code>CGameProcess</code> first and then the plugin's <code>on_frame</code>. This gives the plugin a slot on the game's main thread every frame, which is the only safe place to touch game state.</li>
</ol>
<p>If any step fails, the plugin stays in <strong>safe mode</strong>: no hook and no natives, only a heartbeat over the socket.</p>
<h2>3. Every frame (<code>on_frame</code> in <code>probes.cpp</code>)</h2>
<p>Each frame runs these steps in order:</p>
<ol>
<li><strong>Gate checks.</strong> If the game is paused, or the script engine isn't running yet (main menu, loading), it publishes a "waiting" snapshot and stops for this frame.</li>
<li><strong>Stability check.</strong> <code>GET_PLAYER_ID</code> must return the same sane value for 15 frames in a row (about 0.25 seconds) before anything else runs. This prevents crashes while a save is still loading.</li>
<li><strong>Read the player</strong>, all through natives:
<ul>
<li>Health, armour, money and wanted level.</li>
<li>Current weapon, with clip and total ammo. Ammo is skipped when unarmed, because calling the ammo natives with weapon 0 can crash the game.</li>
<li>In a vehicle: model, display name, speed and engine health.</li>
<li>Radio station and episode (GTA IV, The Lost and Damned or The Ballad of Gay Tony).</li>
</ul>
</li>
<li><strong>Publish</strong> everything as one snapshot.</li>
<li><strong>Run queued commands</strong> from the app (see section 6).</li>
</ol>
<h2>4. Passing data between threads (<code>snapshot.cpp</code>)</h2>
<p>Only the game thread touches the game. It fills a plain struct and swaps it in under a lock. The network threads only copy the latest struct out, so no game pointer ever leaves the game thread.</p>
<p>There is no history buffer, because a HUD only needs the newest sample.</p>
<h2>5. The network server (<code>bridge.cpp</code>)</h2>
<p>The server listens on <code>127.0.0.1:47801</code> (loopback only). For each connected client it:</p>
<ul>
<li>Sends one <code>hello</code> line with the exe fingerprint.</li>
<li>Every 50 ms (20 times a second), sends either a <code>state</code> line with the full snapshot, or a <code>tick</code> line if there is no snapshot yet.</li>
<li>Sends any pending <code>ack</code> lines.</li>
<li>Runs a separate reader thread that parses incoming <code>cmd</code> lines and queues them.</li>
</ul>
<p>Every message is a single line of JSON, so <code>nc 127.0.0.1 47801</code> shows the raw stream.</p>
<p>This works across apps because the Wine processes inside GameHub Lite are ordinary Linux processes on Android, so <code>127.0.0.1</code> inside Wine is the same loopback the GTC app sees.</p>
<h2>6. Commands (<code>commands.cpp</code>)</h2>
<p>Tapping a radio station sends a line like this:</p>
<pre><code class="language-json">{"v":1,"type":"cmd","id":7,"name":"set_radio","args":{"station":9}}
</code></pre>
<p>The reader thread puts the command in a 32-slot queue. On the next frame, <code>on_frame</code> drains the queue on the game thread and calls the matching native:</p>

Command | Native
-- | --
set_weapon | SET_CURRENT_CHAR_WEAPON
set_radio | RETUNE_RADIO_TO_STATION_INDEX


<h3>Live HUD layout</h3>
<ul>
<li><strong>On foot:</strong> a 2×2 grid of money, weapon (name and clip/total), vehicle and radio, with health and armour bars underneath.</li>
<li><strong>In a vehicle:</strong> three columns (money and radio, weapon, vehicle with mph and engine health), then a full-width <strong>radio picker</strong> you can tap to change station.</li>
<li><strong>Episode colours:</strong> accent colours change with the episode.</li>
</ul>
<p>A few details:</p>
<ul>
<li>Health is drawn out of 200, because GTA IV reports health on a 100 to 200 scale.</li>
<li>Vehicle speed is converted from m/s to mph.</li>
<li>Reading the radio station returns a per-episode index, but setting it takes a global index. <code>RadioPanel.kt</code> translates between the two so the right button lights up.</li>
</ul>
<h2>Known limitations</h2>
<ul>
<li>
<p><strong>No weapon picker yet.</strong> The <code>set_weapon</code> command works end to end, but there is no picker UI. The plugin also doesn't fill the owned-weapons list: <code>GET_CHAR_WEAPON_IN_SLOT</code> caused crashes in testing, so it is disabled in <code>probes.cpp</code>.</p>
</li>
<li>
<p><strong>Fixed health and armour maximums.</strong> <code>max_health</code> and <code>max_armor</code> exist in the snapshot but are never set, so the HUD uses fixed maximums of 200 and 100.</p>
</li>
<li>
<p><strong>The per-frame hook is off in a default local build.</strong> <code>asi/CMakeLists.txt</code> defaults <code>THORBRIDGE_ENABLE_HOOK</code> to <code>OFF</code>. The GitHub Actions build turns it on, but a plain <code>./build.sh</code> does not. A plugin built without the hook loads and resolves everything, then stays in safe mode, so the HUD never receives game data. To build locally with the hook on:</p>
<pre><code>cd asi
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=cmake/mingw-i686.cmake -DCMAKE_BUILD_TYPE=Release -DTHORBRIDGE_ENABLE_HOOK=ON
cmake --build build
</code></pre>
</li>
</ul></body></html>