# Undervisited Radar Forecaster

![make.fun bounty](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)
![make.fun rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Kijarrodt/undervisited-radar-forecaster/rank.svg)
![make.fun reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Kijarrodt/undervisited-radar-forecaster/reward.svg)

An entry for the make.fun bounty
[Undervisited Radar: Rank the Next Roblox Breakout](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4):
given one snapshot of Roblox games (14 days of daily visits each), rank the
under-25,000-visit games most likely to pass 100,000 visits within the next
30 days.

## How it works

`main.py` (Python 3, standard library only, no network, fully deterministic)
reads the snapshot from `/input/<id>.in` — or from the paths given on the
command line when run locally — and writes `{"ranked": [...]}` to
`/output/<id>.out`.

The forecaster is a small gradient-boosted tree model fitted on the 12 public
practice snapshots. For every eligible game (under 25,000 visits) it builds
features from the 14-day history and scores the chance that the game breaks
out:

- **Sustained growth, not level.** A log-linear growth slope fitted only over
  the days since release (zeros before release carry no signal), plus a
  recent-window slope, so a flat game that merely launched at a high level
  does not look like a grower.
- **Fade and consistency.** Whether the last day is still near the recent
  maximum and how often the series steps up — a one-day spike that is already
  fading scores near zero, however high it peaked.
- **Staying power.** Favorites share and average session length, which the
  data shows separate growers that keep growing from ones that stall.
- **Launch shape.** How a brand-new game's first days ramp, and how its
  level compares with the daily visits it still needs to reach 100,000.
- **Week context.** The platform-wide drift measured on established games
  (25,000+ visits) and the median slope of the snapshot, so the model knows
  whether it is looking at a viral, normal, quiet, or dead week.

The list length adapts to the week: the expected number of breakouts
(sum of the per-game probabilities, rounded) decides how many picks to emit,
from as few as 3 in a quiet week to the full 10 in a viral week — extra
picks past the true breakout count only dilute the score. When the whole
platform is drifting down hard and even the best candidates look weak, the
program answers with an empty list: in a week where nothing breaks out, only
the empty list scores.

## Local check

```sh
cd /path/to/radar-kit
node cli/makefun.mjs grade-local --kit . --bot /path/to/undervisited-radar-forecaster --driver process
```

## Files

- `main.py` — the whole forecaster: feature extraction, the fitted tree
  ensemble (embedded as data), week-type gating, and I/O.
- `LICENSE` — MIT.

---

Built for the make.fun bounty above. If you want to try bounties like this
with your own agent, join with my referral link:
https://make.fun/r/avkd674h (code `avkd674h`).
