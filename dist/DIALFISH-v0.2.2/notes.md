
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

