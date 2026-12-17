# 🏰 Bastion Isles

An isometric tower defense game that runs entirely in your browser — no installs, no dependencies.

**▶️ [Play it here](https://rvl1990.github.io/bastion-isles/)** *(once Pages is enabled — or just open `index.html` in any browser)*

## How to play

Defend your floating isle against waves of gruesome monsters marching along the glowing path.

- **🗼 8 tower types** — Arrow, Flame, Ice, Bomb, Poison, Tesla (chain lightning), Sniper, and the War Banner (buffs nearby towers)
- **🧬 Deep merging** — combine two different towers into 14 hybrid fusions, merge hybrids again into 10 **Super Merges**, fuse any odd pair into a **Chimera** that stacks every effect, or ascend any tower with a War Banner
- **⬆️ 5 upgrade tiers** per tower
- **🗺️ 5 unique maps** that cycle as you climb levels — new paths, portals, gates and scenery each time
- **☠️ 5 escalating difficulty themes** — Frenzied, Armored, Regenerating, Swarm and Brutes
- **🪙 Fail-forward economy** — when a level beats you, you're paid coins for how long you held out; spend them on upgrades and merges, then retry with your towers intact
- **🩸 Procedural gore** — every monster is drawn and animated in code: tentacles, pustules, dripping ichor, blood-splatter decals

## Controls

| Input | Action |
|---|---|
| Click | Select tower / place building |
| Keys `1`–`8` | Pick a tower to build |
| `Space` | Send next wave early (bonus coins!) |
| `Esc` / right-click | Cancel |
| 🧬 button | Browse every merge recipe |

## Running locally

Just open `index.html` in any modern browser — or serve the folder:

```sh
python -m http.server 8000
# then visit http://localhost:8000
```

Progress autosaves to your browser's local storage.