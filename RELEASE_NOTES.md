# DIALFISH release notes

> Reel Thunder: a multiplayer fishing game in ANSI for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip and
Setup.exe) and is shipped in the package as DIALFISH\DIALFISH.RLN.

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
