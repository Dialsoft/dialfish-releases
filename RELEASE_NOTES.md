# DIALFISH release notes

> Reel Thunder: a multiplayer fishing game in ANSI for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip and
Setup.exe) and is shipped in the package as DIALFISH\DIALFISH.RLN.

## v0.2.2 (2026-12-26) Whole pictures

> Rows no longer break at the right edge of the screen

Fixed
- The BBS wraps words in a line that reaches column 80, also in a full
  screen picture. Rows lost their right end, which landed at the start of
  the next row. DIALFISH now places the cursor again before a line gets
  that long.
- The BBS counts sound commands as text as well, and could put a line break
  into the picture just before a sound. That no longer happens.
- No more stray letters after a screen transition. An update could stop
  halfway, and what it left out stayed on the screen.

Nothing else has changed. Anglers, records and your settings stay as they
are.

## v0.2.1 (2026-12-25) The Dialsoft installer

> The same installer as DIALMENU, with the animated logo

- New installer and uninstaller: animated Dialsoft logo, live checks of the
  folder, a progress bar, and a last page that says what to do next.
- It finds the BBS on other drives, and notices by itself when you shut the
  BBS down.
- Updates keep what you changed in DIALFISH.MSG. The old file is saved in
  DIALFISH\BACKUP as well.
- Uninstall from Windows Settings > Apps. Players and records stay unless
  you tick the box to delete them.
- The game itself is the same as v0.2.

## v0.2 (2026-12-25) Turn it up

> ANSI music and sound effects for everybody, and a lake that is never quiet

ANSI music
- Every effect now has an ANSI music version, and effects play while the
  music plays. In v0.1, callers with ANSI music heard no effects at all
  during a tune.
- An effect takes the melody's place for a moment, and the melody comes back
  on the beat. Big moments (a bite, a strike, a record) always get through.
- The tunes sound fuller: bass and chords fill the long notes of the melody.
- The melodies play an octave lower. v0.1 had them too high and shrill.
- Sound check: S on the title screen plays a short tune four ways and asks
  if you heard it. That turns sound on in programs that never say what they
  can play, and it is remembered.
- SyncTERM's own kind of ANSI music, which works in older SyncTERMs without
  changing a setting.

New sounds, for every kind of terminal
- A ding when the cast meter is near the top: let go now.
- The line creaks before it snaps, and sighs when it goes slack.
- Motors putter, paddles dip, jumping fish splash back in, waterspouts roar,
  the fish finder pings, and the last ten seconds of a tournament tick.
- Birds, gulls, frogs, crickets, wind, rain and a rooster at dawn, depending
  on the hour and the weather. Windows and lists make small sounds too.

For the sysop
- New setting "Sounds of nature" on setup screen 3. What you set on the
  setup screens is kept. Options changed in CNF have to be set again.
- This version has a new DIALFISH.MSG. Setup.exe installs it and saves the
  old one in DIALFISH\BACKUP. With the zip, copy DIALFISH.MSG as well as the
  DLL, and delete DIALFISH.MCV.

## v0.1 (2026-12-25) First release

> Everybody fishes the same lakes at the same time

The fishing
- 200 real freshwater fish, each with its own look, size, depth, favorite
  bait and temper. 20 famous lakes, each with its own fish: Hopatcong,
  Okeechobee, Champlain, Fork, Erie, Lake of the Woods, Guntersville,
  Tahoe, Mead, Iliamna, Great Bear, Loch Ness, Balaton, Baikal, Biwa,
  Tonle Sap, Victoria, Balbina, Nahuel Huapi and Argyle.
- You see it all from the side: cast, and the picture follows your lure
  under the water, where the fish come and look at it.
- A real fight: keep the line tight but not too tight, pull against the
  fish, bow to it when it jumps.
- Points for length, weight and kind. Your first of each kind, trophies
  and board records count extra. 50 levels.
- Endangered fish go back, and the biologists pay you for the report.
- Every lake has a legend that only shows up in a storm.

Weather
- Day and night, clouds, rain, snow, fog, rainbows and northern lights.
- Storms with lightning, waterspouts, high waves and rogue waves. Boats
  rock, take on water and go over. That is when the big ones bite.

Money
- Sell fish, win tournaments, buy better gear, sell the old.
- 9 rods, 9 reels, 9 lines, 13 baits and lures, 8 boats and 10 kinds of
  gear, from a cane pole to a yacht.
- A swap meet, where players sell gear to each other, even while away.
- The market on every lake wants one kind of fish and pays extra for it.

Together or alone
- Up to 64 callers. You see each other's boats, rods and catches.
- Tournaments start by themselves on all lakes at once. House anglers
  join in, so a single player has somebody to beat.
- Talk on your lake with speech bubbles, or by radio to all lakes.
- Records for every fish, the best anglers, and news.

The picture and the sound
- Ten transitions, a plane over a world map, storms that split the screen.
- Works on any 16-color ANSI terminal; 256 colors for terminals that have
  them. Only what changes is sent, never more than the line can take.
- Eleven original tunes and 26 sound effects for terminals that can play
  them (DialComm, SyncTERM, ANSI music). Terminals are asked first.

For the sysop
- 51 settings on three setup screens inside the game (keys 1, 2 and 3 on
  the title screen). Changes work at once, also for people on a lake.
- 0 on the title screen begins a new season: records are cleared, players
  keep what they have.

Safety
- Every setting and every loaded player is range-checked. The record file
  is written through a temporary file and checked with a CRC; a damaged
  one is set aside as DIALFISH.WLD.BAD.
- A DIALFISH.MSG from another version turns the game off with an audit
  trail note instead of reading wrong settings.
- Hanging up saves the player and gives the line back clean.

Testing
- Every build first runs the test suite: the rules with computer anglers
  on all 20 lakes for hours, thousands of screens replayed on an
  independent terminal, and the real module on a stand-in BBS with eight
  callers.
- Not yet run on a live board.
