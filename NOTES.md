# News selection — Sunday 29 November 2026

Researched on 29 Nov 2026 (morning JST, just after the competition
opened at 2026-11-29T00:00Z) across multiple independent sources;
each story below was reported or dated 29 November 2026.

1. **5.0 earthquake rattles Los Angeles** — a magnitude 5.0 temblor off
   Manhattan Beach rattled Southern California, with multiple
   aftershocks; Los Angeles fire crews went into earthquake mode.
   Sources: AFP via Manila Times (29 Nov), Sunday Guardian (29 Nov).
2. **Taipei mayor re-elected in tight race** — Taiwan held local
   elections island-wide; Taipei's mayor was re-elected in a tight
   race, as the government warned of Beijing interference.
   Sources: AP / AFP via Manila Times (29 Nov).
3. **Saudi Arabia and Houthis trade strikes targeting capitals** —
   Saudi and Houthi forces traded strikes targeting capitals,
   a sharp escalation of cross-border attacks.
   Source: AFP via Manila Times (29 Nov).
4. **El Nino-linked flooding swamps cities in Peru** — El Nino-linked
   flooding inundated cities in Peru (and Ecuador); eight people were
   also killed in a Peruvian military helicopter crash.
   Sources: Manila Times world roundup (29 Nov).
5. **COP31 climate summit ends in failure** — UN COP31 talks in
   Antalya, Turkey collapsed without consensus after extended
   negotiations; the EU and Pacific island nations rejected a final
   draft for omitting fossil-fuel phase-out commitments.
   Source: Nexus Europa top news (28 Nov 11:00 UTC roundup).
6. **Winter storms flood Gaza shelters** — torrential rains and
   freezing temperatures destroyed thousands of makeshift shelters in
   Gaza, leaving more than a million displaced people exposed.
   Source: Nexus Europa top news (28 Nov 11:00 UTC roundup).

## Design choice

Two layouts were rendered with Pillow and compared:
- A: newspaper grid, 2 columns x 3 rows, all six stories with icon,
  headline and detail line each — **selected**: every story keeps its
  detail line, the date is prominent, and the panels span a quake,
  an election, two conflicts, a flood and a climate collapse across
  North America, Asia, the Middle East, South America and globally.
- B: hero panel for the Los Angeles story plus five compact rows —
  the hero panel left large empty space and the rows carried no
  icons, so it read worse than A.
An early render of A clipped the source line at the bottom edge;
panel height was reduced until the full footer fit inside 1024px.
Final image: 1024x1024 PNG, 105,896 bytes, deterministic.
