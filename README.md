# Power Grid Optimizer

This project started at an AI hackathon at the University of Oviedo. The goal is to place six transformers close to hospitals and industrial sites while ensuring that each industrial site has redundant coverage.

## How it works

Python selects empty cells next to roads and away from protected buildings. Gemini suggests six coordinates. The validator checks the placements and requires each industrial site to have at least two distinct transformers within a Manhattan distance of 3. The score sums the distance from each hospital and industrial site to its nearest transformer. The script sends feedback to Gemini for the next attempt and keeps the best valid result.

The project uses Python, LlamaIndex, and the Gemini API. This version uses `gemini-3.5-flash-lite`.

## Getting started

From the repository folder, install the dependencies with Python 3.10 or later.

```bash
python -m pip install -r requirements.txt
```

Copy `.env.example` to `.env` and set `GOOGLE_API_KEY` to your Google AI Studio API key. In PowerShell, use `Copy-Item .env.example .env`.

```bash
python power_grid_optimizer.py
python power_grid_optimizer.py 0
python power_grid_optimizer.py 1
python power_grid_optimizer.py 2
python power_grid_optimizer.py 3
python power_grid_optimizer.py 4
```

The first command runs case `0`. The script makes four attempts by default. Add `--intentos 1` for a quick test. If it finds a valid solution, it saves the map in `salidas/` using the input filename. Running the same case again overwrites its previous output.

## Input maps

All five maps are synthetic. Each case uses six transformers. Larger maps include more industrial sites that require redundant coverage.

| Case | File | Grid size | Industrial sites |
| --- | --- | --- | ---: |
| 0 | `0.txt` | 10 × 10 | 1 |
| 1 | `1.txt` | 20 × 20 | 2 |
| 2 | `2.txt` | 24 × 24 | 3 |
| 3 | `3.txt` | 32 × 32 | 5 |
| 4 | `4.txt` | 40 × 40 | 9 |

## Project history

This project started in the [original hackathon repository](https://github.com/sergiomaray/ai-hackathon-gemini), which contains the earlier commit history.
