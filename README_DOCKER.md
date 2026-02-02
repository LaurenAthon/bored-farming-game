# Running the Stardew Valley Style Farming Game in Docker

This is a competitive farming game where players race to reach Level 3 first.

## Quick Start

### Build the Docker image:
```bash
docker build -t farming-game .
```

Or use the provided script:
```bash
docker_build.bat
```

### Run the game:
```bash
docker run --rm farming-game
```

Or use the provided script:
```bash
docker_run.bat
```

The game will run and output the result in JSON format when a player reaches Level 3.

### Run with custom arguments:
```bash
docker run --rm farming-game python main.py --players 1 --seed 42 --mode jam
```

## What the Game Does

**Stardew Valley Style Farming Game** - Race to Level 3:
- Farm crops (corn and tomatoes) for EXP and gold
- Chop trees for wood and apples
- Sell wood to merchant for gold and EXP
- Buy seeds from merchant
- First player to reach Level 3 wins

## Gameplay Mechanics

- **Tilling**: +1 EXP per tile
- **Planting**: +5 EXP per seed
- **Harvesting**: +5 EXP per crop (1-3 crops per harvest)
- **Eating food**: +10 EXP per item
- **Selling wood**: +3 EXP + 5 gold per piece
- **Unlocks**: Axe at 50 EXP, Tomato at 100 EXP
- **Victory**: First to Level 3 (200 total EXP)

## Controls

- **WASD**: Movement
- **E**: Use tool/plant seed/interact with merchant
- **Left-click**: Use tool/plant seed/eat food
- **Right-click**: Plant seed/harvest crop
- **Mouse wheel**: Scroll inventory
- **1-0 keys**: Select inventory slots
- **ESC**: Pause menu

## Output Format

The game outputs results in this format:
```json
RESULT: {"scores": [250, 0, 0, 0], "winner": 0, "meta": {"mode": "jam", "total_items": 250}}
```

Score is calculated from: items collected + gold + experience.

## Testing Locally (without Docker)

You can also test locally:
```bash
# Install dependencies
pip install -r requirements.txt

# Run the game
python main.py --players 1 --seed 123 --mode jam
```

Or use the provided script:
```bash
run_game.bat
```

Note: You may need to set up a display or use Xvfb for headless operation on Linux servers.

## Files Included

- Game code: `main.py`, `level.py`, `player.py`, `overlay.py`, `soil.py`, `sprites.py`, etc.
- Graphics: `graphics/` directory with all sprites and UI elements
- Map: `map/` directory with Tiled map file
- Fonts: `body_font.ttf`, `header_font.otf`
- Docker: `Dockerfile`, `docker_build.bat`, `docker_run.bat`
