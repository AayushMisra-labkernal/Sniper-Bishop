# Sniper-Bishop

A lightweight chess analysis and visualization toolkit to let players analyze and visualize their games without requiring a paid subscription to commercial services.

This repository contains a minimal Jupyter notebook to parse PGN game data using python-chess, plus basic scaffolding to get started.

## Features
- Parse PGN files and load games with python-chess
- Jupyter notebook example to get you started

## Quickstart

1. Clone the repository:

   git clone https://github.com/AayushMisra-labkernal/Sniper-Bishop.git
   cd Sniper-Bishop

2. Create a virtual environment and install dependencies:

   python -m venv .venv
   source .venv/bin/activate   # or `.venv\Scripts\activate` on Windows
   pip install -r requirements.txt

3. Open the notebook with Jupyter:

   jupyter notebook notebooks/parse_pgn.ipynb

4. Replace the `all_games` placeholder in the notebook with your PGN content (or load from a .pgn file) and run the cell.

## Notebook: notebooks/parse_pgn.ipynb
The notebook includes a single code cell that reads a string variable named `all_games` (you can paste your PGN data or read it from a file) and parses all games using `chess.pgn.read_game`.

Example usage in Python (outside the notebook):

```python
import chess.pgn
with open('my_games.pgn') as f:
    games = []
    while True:
        game = chess.pgn.read_game(f)
        if game is None:
            break
        games.append(game)
    print(f"Total games: {len(games)}")
```

## Next steps / Suggestions
- Add scripts to convert parsed games into structured datasets (CSV/JSON)
- Add visualizations (move distribution, opening heatmaps, player statistics)
- Integrate with interactive visualization libraries (Plotly, bokeh)

## License
This project is released under the MIT License. See `LICENSE` for details.
