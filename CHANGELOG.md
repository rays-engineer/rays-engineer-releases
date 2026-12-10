# Changelog

All notable changes to Rays Engineer. The app shows this file under Settings › Changelog, and each
release publishes its version's section as the release notes.

<!--
Format (parsed by Rays_Engineer.Desktop/src/shared/changelog.ts):
  ## [Unreleased]            changes on main that are not released yet
  ## [1.2.0] – 2026-11-05    one section per release, newest first
  ### Added | Changed | Fixed | Removed
  - one line per change (`code` and **bold** are allowed)
Before creating release/x.y.z, rename [Unreleased] to [x.y.z] – <date>; the release fails
without a section for its version.
-->

## [0.0.3] – 2026-12-10

### Added

- LMU: **race results** from LMU's result logs (`UserData\Log\Results`) in each session — finishing position overall and in class, places gained, best lap vs the field, position per lap, and an **Incidents** list (contacts, penalties with reason, track-limit warnings, damage). Click an incident to see its lap in the traces at that moment. The lap table shows your position after each lap.
- **Career** page: races, wins, podiums, positions gained, incidents per 100 km, distance since your last incident, share of invalid laps, penalties by reason, every result — and personal bests (best and theoretical lap) per track and car for all games, sortable by every column. LMU shows the incident map, the results and the personal bests as tabs.
- Career › **Incident map**: where on a track your incidents happened over all your sessions there (contacts, penalties, track limits, damage) — click one to see it in the traces.
- LMU: **Watch in LMU** opens a session's replay in LMU, also 5 s before an incident — through the optional **LMU connection** (Settings, off by default) to LMU's own local API on this PC.
- Claude: tool `get_session_result` — LMU's result with the incidents, the corner they happened in and the places they cost.
- `.rses` exports of LMU sessions include the result.
- LMU: **voice feedback while you drive** — from LMU's shared memory, compared with your best LMU recording of the track and car (Settings › LMU live data shows the connection; not checked against the game yet).
- LMU: **Tyres & fuel per lap** in the result (compound, tyre wear, fuel, virtual energy from LMU's log).
- LMU: after a tyre change, Conditions names the compound (from the result logs and live data) instead of "Compound #n".
- LMU: the session shows LMU's picture of the car once fetched through the LMU connection.
- LMU: **official track maps** — with the LMU connection the track map and corner map draw LMU's own centre line and pit lane (fetched once per layout, then kept), so the track shows correctly even when a lap left it or covers only part of it.
- **Analysis panes**: split the analysis into up to four panes — drag a tab onto a pane's edge for a new pane
  on that side of it, or into another pane; drag the dividers to resize. The layout is remembered per game.
- The **sidebar** can be collapsed to its icons (button at its bottom); the app remembers it.
- All analysis tabs follow the same cursor, zoom and corner: hovering a chart moves the dot on the track map,
  highlights the corner in **Corners**, switches **Corner map** to it and marks the mini-sector and balance
  moment; hovering the track map or a corner shows the cursor in the charts.
- AC Rally: corners follow the co-driver's pacenotes **read from your own AC Rally installation** (found in your Steam libraries or chosen in Settings › **AC Rally pacenotes**). The game files are Oodle-compressed: the app uses an Oodle library (`oo2core_*_win64.dll`) already on your PC — from the game's folder or one you choose — and downloads nothing. Without it, corners come from the speed trace.
- Settings › About › **Licenses**: the app's license terms (no warranty, privacy, trademarks) and the licenses of the open-source components it contains. The installer shows the terms before installing, and the files are in the installation folder.

### Changed

- All debugging tools (raw captures, LMU API answers, Inspect .duckdb, worker check) are in one place: Settings › **Diagnostics**, collapsed — not needed for normal use. The Recording page no longer has the raw capture.
- No menu bar: pressing Alt no longer shows File / Edit / View / Window / Help.
- The track map, the values at the cursor and the conditions moved from the side of **Traces** into their own
  **Track map** tab (next to Traces by default).
- Clicking a corner zooms the charts without switching tabs when Traces is already visible in another pane.
- **0.0.3 is the last version on GitHub.** From 1.0, Rays Engineer comes from **Steam only** (free): Steam installs and updates it, and Settings › About no longer links to GitHub downloads.

### Fixed

- ACC: **sector times** were wrong with three or more sectors — S2 showed S1 + S2, and S3 showed S3 − S1 or nothing. ACC sessions you already recorded are corrected when the app re-reads them.
- Importing into an empty session list now shows the result there too — before, a failed import (e.g. a recording of a game this version does not support) did nothing visible.

## [0.0.2] – 2026-11-09

### Fixed

- ACC: the track map was mirrored (also in recordings made so far), which also threw off the Balance view (it compares steering with the driven line).
- Analysis › Traces: switching an extra chart's wheel (FL/FR/RL/RR), adding or removing a chart no longer jumps back to the top.
- ACC: **voice feedback** stayed silent — without a track length from the game the live lap was too short to analyse; the app now measures it like the recording does.
- Importing an `.rlap` shows only the exported lap, not the second or so before and after it as extra laps.
- Settings › About: **Report a bug (Discord)** and **Downloads** open the current Discord invite and the new releases page.

### Changed

- Analysis › Traces: the steering chart's scale fits the laps shown (ACC rarely steers past ±40 % of full lock) instead of a fixed ±100 %.

## [0.0.1] – 2026-10-31

### Added

- **Le Mans Ultimate**: finds LMU's telemetry folder, watches it and indexes new recordings.
- **Assetto Corsa, ACC and Assetto Corsa Rally**: the app records them live from the games' shared memory. Pick the game on start (or set a startup game in Settings) and switch it in the sidebar; sessions, references and settings are kept per game.
- AC Rally stage runs with corners from the game's own pacenotes.
- ACC: the app measures the lap length itself, so analysis by distance works.
- AC, ACC and AC Rally recordings keep **every value the game sends**: DRS, ERS, KERS, TC/ABS, engine map, fuel, damage, tyre wear and temperatures (inner/middle/outer) and more, as extra channels in Analysis › **+ Channel** (with a filter). Values a car does not have are left out.
- Raw capture on the Recording page and in Settings › Diagnostics, to verify the games' data formats.
- Sessions with laps, official lap times, validity and sector times; notes and tags.
- Reference lap per game + track + car (fastest valid lap).
- Analysis by distance against the reference: delta, speed, throttle, brake, steering, gear and any other recorded channel.
- Track map and corner table.
- Analysis tabs **Corner map**, **Consistency**, **Balance** and **Setup**.
- Gear choice analysis per corner.
- **Tyres per lap** in the Conditions panel: the compound (AC, ACC with the tyre set; LMU from the setup, with tyre changes in the pits) and the tyres' condition (LMU, AC); laps on other tyres are highlighted, and the Setup tab's fair-test check uses the compound. Claude sees both too.
- Export and import of sessions (`.rses`) and single laps (`.rlap`).
- Live voice feedback: a race-engineer call after every valid lap (AC, ACC) and a debrief after each rally stage (AC Rally), German or English, optionally with local Piper voices.
- Claude integration: Claude Desktop or Claude Code on the same PC can analyse your laps and save tips as notes (Settings › Claude).
- Changelog under Settings › Changelog.
- **Report a bug (Discord)** and **Downloads** in Settings › About; they open in your browser.
