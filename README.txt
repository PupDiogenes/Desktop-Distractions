Pup Diogenes Presents: Minions 1.8.1 - source

A native Go port of Minions 1.5 (no Flash), built with Ebitengine. The same
code builds for Windows, Linux and macOS. The art, sounds and fonts come from
the original game data.

Public beta server
  In Minions: Settings -> Server, enter 168.138.75.127, press Test, then
  Save and go to Game Lobby. (Port 27777, hosted on Oracle Cloud's free
  tier.) Setting up your own server: see Playing_Minions_online in the
  server download.

New in 1.8.1
  - The map has its side gaps back: the walls in front of each base stop
    13 cells short of the edges, as in the original, so there are three
    ways into each base area (the map art was edited to match;
    tools/map_side_gaps.py, from tools/map2_original.png).
  - The end of a match: VICTORY! for the winners (a metal title slams
    onto the field, which ripples and cracks; debris, dust, a lens flare and
    fireworks), Defeat for the others in the original results-panel style.
    Then the stats.
  - Stats: the winning team first, each team ranked by points (King of the
    Hill: by time on the hill, which also picks the MVP). King of the Hill
    shows Hill time and drops the Towers column; Elimination shows Lives
    left. The button online says "Back to Game Setup".
  - Hold Tab: a compact live scoreboard, the two teams side by side (hero
    and level, kills, deaths, hill time or lives, and everyone's ping).
  - Ground abilities (Grenade, Stun Bolt, Mortar, Glue Bomb) click through
    units to the ground under the cursor; they can be aimed at walls (even
    when chosen with the cursor already on one), and the grenade, stun
    bolt and glue bomb burst where they hit a wall (the mortar is lobbed
    over).
  - The mouse cursor draws above the Esc menu, scoreboard and console.
  - Callouts: Retreat! is now Defend!: bots go to the spot you point at and
    fight anything that comes within 8 cells of it. Bots follow the latest
    callout for 10 seconds.
  - Doc (Normal bots and up) stays 5 cells behind the front line (our
    most advanced minion, or the most advanced enemy if the minions are
    past it), level with the teammate who's most hurt; he shoots from
    there instead of chasing, and doesn't fall back all the way home with a
    retreating teammate.
  - The server keeps records in its folder: logs/ (each run's console, in
    and out), replays/ (each match: settings, seed, every turn's orders and
    the chat, in match time) and debugging/ (each match: players, versions,
    pings, who the others waited on, hash checks and desyncs, drops,
    rejoins and the result each game reported). Every file name carries
    the version. The server is delivered as a "Minions <version> Server"
    folder.
  - The game's own replays are named Minions-<version>-replay-<date>.json.

New in 1.8: online play
  - MinionsServer is a separate text console program that runs the lobby,
    the game rooms and the chat. Players connect to it from Game Lobby;
    the server address is in Settings (Find looks on your network, Test
    checks a connection). Everyone plays as a guest under their Settings
    name; the server refuses a name that's already online.
  - Game Lobby lists the server's games, with lobby chat. Create Game is
    the setup screen as before, now shared: the host sets teams and rules,
    other players join into empty seats (or bots' seats) and press Ready;
    the match starts 10 s after everyone is ready. Room chat on the left.
  - Matches run in lockstep: every player's game simulates the whole match
    and the server relays each turn's orders. The pick screen runs on the
    same clock. The games' state hashes are compared every second and any
    disagreement is reported ("Desync") to the players and the server.
  - A player who drops or leaves is replaced by a Balanced bot at the same
    tick on every machine. Restart the game and go to Game Lobby with the
    same name to rejoin: another player's game sends a snapshot and yours
    catches up, then takes the tank back from the bot.
  - Bots are driven by one player's game (the host's; another player's if
    the host drops). When no humans remain, the match ends.
  - In a match: Enter to talk to everyone, Shift+Enter to your team (also
    say / team in the ~ console; ping, players). Match-wide console
    commands are for the room's host online.
  - After a match, "Back to the room" for another.
  - Offline play (Quick Play, and Game Lobby when no server answers) works
    as before.

New in 1.7.5.1
  - Renamed: Pup Diogenes Presents: Minions. The program is Minions-<version>.exe.
  - Esc opens the menu: Play, Settings, Instructions, Leave match (asks
    first), music and sound volume. With one human in the match, the game
    pauses while it's open.
  - Hold Tab for the live scoreboard (mode, hill score or lives left).
  - ~ opens the console. Type help. Commands that change the match mark it
    "modified" (shown on the scoreboard and the end screen) and are
    recorded in the replay.
  - Attack- or move-clicking an enemy chases it. A move-click on the ground
    ends the chase; the turret stays on the target while it's in range.
  - Cutter's saw reaches 2.5 cells (1 cell from its edge): it has to touch.
  - Countdowns (respawn, Elimination picker, the Respawn Wait hint) show
    real seconds at the chosen game speed.
  - Bots: keep heading for a path point instead of re-planning it every
    decision (much less left-right dithering), commit to a direction for
    half a second, sidestep to the open side when stuck, step aside for a
    teammate trying to get past, and plan routes that leave teammates room.
  - A player who leaves while other humans play on is replaced by a
    Balanced bot (for multiplayer, 1.8); with no humans left, the match ends.
  - New bot names: Chellon, Handball, Mikau, digimonhacker, Nedus, Hayek,
    Bilkins. Bots can't be named alycia, scott or Geno123 (players can).

New in 1.7.5
  - Upgrades carry over when you respawn as a different tank (Respawn and
    Elimination): each ability slot keeps its level, up to the new tank's
    maximum; anything left over stays as unspent points.

New in 1.7.4
  - Fix: tanks always respawn at base (short respawn waits and Elimination
    brought them back where they died).
  - Draft: 15 s for the first pick on each team, 10 s per pick after that;
    the clock shows the current turn. If your clock runs out you keep the
    hero shown as yours, if it's still free.
  - Mirror, Random, All and Respawn: a 10 second lineup screen, no LOCK.
  - Elimination: no pick screen. The match opens with 5 seconds before
    the first spawn; pick every tank in game from the tank icons.
  - Pick screen icons sit inside their tiles, like the 1.21 screen.
  - Create Game: every setting is a slider or a toggle (Game Mode is a
    slider too); bot personality is a slider from Nub to Pro.

New in 1.7.3
  - Fix: attack-clicking an enemy drives into range, then holds there and
    fires (Cutter now attacks).
  - Game modes: Pick, Draft, Mirror (no duplicate tanks), All, Random,
    Respawn, Elimination and King of the Hill (beta).
  - Elimination: 1-12 lives; while dead you pick your next tank, and you
    don't respawn until you've picked (the wait still applies).
  - King of the Hill: hold the circle in the middle uncontested to score a
    point a second. First to the point limit (30-90) wins, or the leader
    at the time limit (2-10 min); a tie goes to overtime. Draft picks,
    tanks start at level 5, only the indestructible base towers remain.
  - Lobby and Create Game restyled after 1.5. Every setting is a box you
    drag up or down. Order: Game Mode, mode options, Game Speed (75-500%),
    Tower Health, Respawn Wait, Balance Teams.
  - Bots have names (click to rename); "Noob" is now "Nub".
  - Pro bots only: Shouty lands Mortar and Missile together and Reloads
    for another volley; Cutter stalks the edges, Nitros into a bunched-up
    team, EMPs them and drives off.
  - Balance: Dash damage growth 1.1 to 0.8 per level on a curve; Nanobots
    healing reduced.
  - Bots no longer get stuck at spawn turning back and forth.
  - Pick screen background and Stinger/Cutter art corners fixed.

New in 1.7.2
  - Clicks: attack-click on the ground moves; move-click on an enemy chases;
    attack-click on an enemy fires without chasing. Edge-hover scrolling is
    gone. Callouts also show on the minimap.
  - Create Game: Add/Remove Blue/Red Bot buttons, text shrinks to fit,
    tower health in hit points, respawn wait in seconds, Extermination
    toggle with a drag-to-set lives counter (1-12), game speed 80-200%
    (150% default; 100% is the original), 6v6, bots counter-switch when
    you change teams, new bot-hosted practice games.
  - Unit selection modes: Picks, Draft, Random, Mirror, All (everyone plays
    the host's chosen hero), Random Respawn (mirrored pairs get a new
    random tank at every respawn).
  - Extermination: choose your next tank while you wait to respawn.
  - Six bot personalities: Noob, Balanced, Defensive, Aggressive, Advanced,
    Pro. Bots pick heroes to round out their team.
  - Stats: Points (kills + assists), last-hit kills, per-hero assist rules,
    MVP, and the game over screen says how the match ended.

New in 1.7.1
  Menus
  - One main menu: Game Lobby, Quick Play, Settings, Instructions, plus music
    and sound volume sliders (bottom right).
  - Settings: player name and rebindable controls (keys and mouse buttons).
  - Game Lobby: list of games, Join Game, Create Game. Until online play
    (1.8) the list holds bot-hosted practice games.
  - Create Game: unit selection (Picks / Draft / Random / Mirror), tower
    health 10-250%, balance teams (fills the smaller team with bots),
    respawn wait 10-100%, lives 1-5 or unlimited, game speed 80-150%,
    Add/Remove Bot per team, click a bot to change its difficulty, Switch
    Team, Ready (locks the settings and starts a 10 second countdown).
    Join Game shows the same screen with the settings read-only.
  - Unit selection: LOCK button; when everyone locks the clock drops to
    3 seconds. Bots pick last: something nobody has yet, else Splodge or
    Basher; the last pick on a team takes Doc if the team has none.
    Mirror gives both teams the same random lineup.
  - Game over: full stats table (kills incl. assists, deaths, K/D, damage
    dealt / to heroes / minions / towers / by abilities, taken, healed, XP).
  Controls (defaults, all rebindable)
  - Left click move, right click attack, left click fires the selected
    ability, right click cancels it, D stop, W/S scroll, Space centre,
    X auto-centre, 1/2/3 abilities, Shift+1/2/3 upgrade,
    callouts C Help!, Q Retreat!, A Attack!, Z Watch out!
  - Attacking no longer cancels your waypoint: the tank keeps driving while
    the turret works the target.
  - Pulsing green marker at your destination; ability range ring around the
    tank and the ability's area under the cursor; click and tone sounds.
  Bots
  - Per-hero play styles (Shouty and Stinger kite, Sneaky and Stinger hunt
    weak heroes, Splodge tanks towers, Cutter saws into minion packs, Doc
    follows the front line and repairs, Dash roams to fights).
  - Bots follow team callouts.
  - Pathfinding steers around teammates; lanes follow the gaps tanks can use.
  Fixes
  - Snapshots now restore exactly even when a unit died on the snapshot tick.

game/        Go source
  fl/        small Flash-style display runtime (clips, timelines, text, sound)
  *.go       the game, ported class by class from the 1.5 ActionScript
  host.go    local stand-in for the dead multiplayer servers (lockstep turns)
  match.go   match settings, rules and hero pick modes
  screens.go menus; ui.go is the widget kit; matchstats.go the stats table
  bindings.go controls; feedback.go markers, sounds and callouts
  bot.go, path.go   computer players and their pathfinding
  stats.go   game over statistics
  snapshot.go       state hash, snapshot save/restore
  recorder.go       replay files
  bottest.go        headless bot-vs-bot determinism test
  netmsg/           the network protocol (shared by game and server)
  cmd/server/       the server: lobby, rooms, chat, turn relay, console;
                    records.go writes its logs, replays and debugging files
  victory.go        the VICTORY! / Defeat end screens (1.8.1)
  aimtest.go        dev hooks: MINIONS_AIMTEST=1|wall|win|lose sets up a
                    Quick Play scene for testing aim and the end screens;
                    MINIONS_FXSHOTS=<dir> saves end-screen frames
  netclient.go      the game's connection to the server
  netlock.go        networked lockstep: turns, picks, rejoins
  netlobby.go       online lobby, rooms, chat panels
  nettest.go        network test driver (MINIONS_NETTEST)
  .github/workflows/build.yml  builds Windows, Linux and both Mac versions
  assets/    art/sounds/fonts extracted from the recovered SWF
tools/       asset pipeline (see 1.6 notes); map_side_gaps.py (1.8.1)

Building
  Windows, from any OS with Go 1.24:
    cd game
    GOOS=windows GOARCH=amd64 go build -trimpath -ldflags "-H=windowsgui -s -w" -o Minions-<version>.exe .
  The server (no graphics; builds anywhere for any OS):
    GOOS=windows GOARCH=amd64 go build -trimpath -ldflags "-s -w" -o MinionsServer-<version>.exe ./cmd/server
  It's delivered in a folder "Minions <version> Server" with server.cfg;
  it makes logs/, replays/ and debugging/ there as it runs.
  Linux (needs the X11/ALSA dev packages listed in build.yml):
    go build -trimpath -ldflags "-s -w" -o Minions .
  macOS must be built on a Mac (Apple's graphics frameworks), or let GitHub
  do it: put the contents of game/ at the root of a GitHub repository and
  every push builds all four versions under the Actions tab.
  Mac builds are unsigned: the first time, right-click the app and choose Open.

Network test
  Start the server, then several games with MINIONS_NETTEST=host (one) or
  join (the rest), each with its own MINIONS_PREFS=<file> holding a name
  and the server address. They make a room, ready up and let a bot play
  each tank; MINIONS_NETFAST=1 runs as fast as the turns allow. The server
  logs hash checks and desyncs; "netsim <lag> <jitter>" in its console
  simulates a slow connection.

Determinism test
  MINIONS_BOTTEST=<dir> [MINIONS_CFG=size,pick,towerPct,levels,lives,respawnPct,speedPct,redSize]
  [MINIONS_MAXMIN=25] plays a bot match at high speed, replays it from the
  log, restores a snapshot at 1 minute and replays from there, comparing
  state hashes every second.
