# Rays Engineer

Free, offline telemetry analysis for **Le Mans Ultimate**, **Assetto Corsa**, **Assetto Corsa
Competizione** and **Assetto Corsa Rally** — a Windows desktop app. For LMU it reads the telemetry
recordings LMU writes itself; the other games are recorded live by the app. You compare laps (or
rally stage runs) against your best one by distance.

![Comparing two race laps against the qualifying reference lap](images/analysis.png)

## Coming to Steam

**0.0.3 is the last version on GitHub.** From 1.0, Rays Engineer is published on **Steam** (free),
which installs and updates it. The link follows here and on Discord once the store page is live.

## Download

**[Latest release](../../releases/latest)** — download `Rays.Engineer.Setup.<version>.exe` and run it.
What changed: [`CHANGELOG.md`](CHANGELOG.md).

This repository only holds the downloads, this README and the changelog. The source code is not public.

## Install

1. Run the installer. It is not code-signed, so Windows SmartScreen warns: **More info → Run anyway**.
2. Pick your game on the first screen.
3. LMU: _Automatically Record Telemetry_ must be on — the app shows its state on the **Recording**
   page and can switch it (close LMU first). AC / ACC / AC Rally: nothing to set up, keep
   Rays Engineer open while you drive.

Requirements: Windows 10 or 11, 64-bit.

## Features

- Delta, speed, throttle, brake, steering and gear against a reference lap, synced charts and zoom,
  plus any other recorded channel (tyre temperatures, pressures, fuel, …)
- Track map, corner table and corner map (lines, brake point, apex, throttle-on per lap)
- Analysis panes: put traces, track map, corners and more side by side
- Consistency, theoretical best, under-/oversteer estimate, setup comparison
- LMU: race results with incidents, and a **Career** page with personal bests for all games
- Live voice feedback: a race-engineer call after every valid lap (AC, ACC) and a debrief after each
  rally stage (AC Rally), German or English
- Export and import sessions (`.rses`) and single laps (`.rlap`)
- Optional: ask Claude where you lose time — through Claude Desktop or Claude Code on the same PC

## Privacy

No account, no cloud, no network access: the app blocks every outgoing request, your data stays on
your PC. The optional Claude integration is off until you connect it, and runs through _your_ Claude
app, which sends what Claude reads to Anthropic.

## Bugs and feedback

On Discord: **[discord.gg/HdP2qAQ4cm](https://discord.gg/HdP2qAQ4cm)** — bugs in `bug-reports`,
ideas in `ideas`. Issues and pull requests are switched off here.

## License

[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/) —
you may use and share Rays Engineer for any noncommercial purpose. Commercial use is not permitted.
The full terms (no warranty, privacy, open-source components) are shown by the installer and in the
app under Settings › About › Licenses.

## Trademarks

Rays Engineer is an independent tool and is not affiliated with, endorsed or sponsored by the makers
or publishers of the supported games. All game names and trademarks belong to their owners and are
used only to say which games the app works with.
