# Synapse 🧠

A personal brain-training web app. It installs on an iPhone home screen (Safari → Share → Add to Home Screen) and works offline. Everything is saved on the phone itself, with no account or server.

**Live app:** https://laurencija100.github.io/synapse/

## How it works

- **15 minutes a day.** Each day trains one brain area, cycling **Memory → Processing speed → Logic & planning → Attention**. If you miss a day, the cycle waits for you instead of skipping an area.
- **3 games per day**, rotating through that area's games. Attention has 2 games, so each runs about 7.5 minutes.
- **Adaptive difficulty.** Every game has levels 1–20 that go up when you do well and down when you struggle, keeping you at your edge.
- **Free play.** Any game, any time, from the Games tab.
- **Progress.** Streak, daily goal ring, level per game, and personal bests. Charts and a brain-profile radar are coming.
- **Science notes.** Each game explains what it trains and the research behind it.

## Games

| Area | Game | Based on | Status |
|---|---|---|---|
| 🧠 Memory | Grid N-back | N-back task (Jaeggi et al. 2008) | ✅ Built |
| 🧠 Memory | Memory Palace | Method of loci (Dresler et al. 2017) | Planned |
| 🧠 Memory | History Facts | Spaced retrieval practice | Planned |
| 🧠 Memory | Story Recall | Logical memory / episodic recall | Planned |
| ⚡ Speed | Flash Field | Useful Field of View training (ACTIVE trial) | ✅ Built |
| ⚡ Speed | Odd One Out | Visual search | Planned |
| ⚡ Speed | Quick Math | Arithmetic fluency | Planned |
| 🧩 Logic | Number Series | Series completion (ACTIVE reasoning training) | Planned |
| 🧩 Logic | Pattern Matrix | Raven-style matrices | Planned |
| 🧩 Logic | Story Detective | Critical thinking / argument analysis | Planned |
| 🧩 Logic | Logic Chains | Relational reasoning | Planned |
| 🧩 Logic | Errand Planner | Multiple Errands planning task | Planned |
| 🧩 Logic | Sudoku | Number-placement deduction | Planned |
| 🧩 Logic | Checkers | Strategy vs computer | Planned |
| 🧩 Logic | Riddles | Lateral thinking | Planned |
| 🎯 Attention | Color Clash | Stroop task + task switching | ✅ Built |
| 🎯 Attention | Steady Watch | Sustained attention (SART) | Planned |

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: screens, games and styles |
| `sw.js` | Offline support. Its `CACHE` version is bumped with each update so phones fetch the new files. |
| `manifest.json` | Name, icon and colours for the home-screen install |
| `icon-*.png` | App icons |

## Updating

Upload the changed files to this repo (**Add file → Upload files → Commit changes**). On the phone, close and reopen the app once or twice to pick up the new version.

## Backup

Progress lives in the phone's browser storage. Use **Progress → Export data** now and then to save a backup file, and **Import data** to restore it.
