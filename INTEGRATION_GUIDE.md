# Stardew Valley Clone + GameJam Framework Integration Guide

## Overview
This document explains the step-by-step process of integrating a standalone Stardew Valley clone with the GameJam framework to create a mobile-compatible, containerized farming game.

## Pre-Integration State

### Stardew Valley Clone (Original)
- **Location**: `C:\Users\kende\OneDrive\Desktop\GameJam\StardewValleyClone\SDV-Python-Clone`
- **Structure**: Standalone pygame application
- **Entry Point**: `code/main.py` with simple Game class
- **Dependencies**: pygame only
- **Graphics**: Relative paths (`../graphics/`)
- **Controls**: Keyboard only (WASD, number keys)
- **Display**: Fixed 1280x720 window

### GameJam Framework (Original)
- **Location**: `C:\Users\kende\OneDrive\Desktop\GameJam\GameJamRepo`
- **Structure**: Template-based minigame system
- **Features**: Mobile controls, Docker support, JSON results
- **Entry Point**: Template main.py with argument parsing
- **Dependencies**: pygame + mobile control system

## Integration Process

### Step 1: File Migration
```bash
# Copy Stardew Valley code files
xcopy C:\Users\kende\OneDrive\Desktop\GameJam\StardewValleyClone\SDV-Python-Clone\code\* c:\Users\kende\OneDrive\Desktop\GameJam\GameJamRepo\ /Y

# Copy graphics assets
xcopy C:\Users\kende\OneDrive\Desktop\GameJam\StardewValleyClone\SDV-Python-Clone\graphics c:\Users\kende\OneDrive\Desktop\GameJam\GameJamRepo\graphics\ /E /I /Y

# Copy map files
xcopy C:\Users\kende\OneDrive\Desktop\GameJam\StardewValleyClone\SDV-Python-Clone\map c:\Users\kende\OneDrive\Desktop\GameJam\GameJamRepo\map\ /E /I /Y
```

**Files Copied:**
- `helpful.py`, `level.py`, `overlay.py`, `player.py`, `settings.py`
- `soil.py`, `sprites.py`, `timer.py`, `transition.py`
- Complete `graphics/` directory (122 files)
- Complete `map/` directory (11 files)

### Step 2: Path Resolution
**Problem**: Stardew Valley used relative paths (`../graphics/`) that broke after file migration.

**Solution**: Updated all file paths to use current directory (`./graphics/`)

**Files Modified:**
```python
# player.py
path = './graphics/character/' + animation  # was '../graphics/character/'

# level.py  
mapData = load_pygame('./map/map.tmx')  # was '../map/map.tmx'
waterFrames = importFolder('./graphics/water')  # was '../graphics/water'

# overlay.py
overlayPath = './graphics/overlay/'  # was '../graphics/overlay/'

# soil.py
self.soilSurf = pygame.image.load('./graphics/soil/o.png')  # was '../graphics/soil/o.png'

# sprites.py
self.stumpSurface = pygame.image.load('./graphics/stumps/...')  # was '../graphics/stumps/...'
```

### Step 3: Dependency Management
**Added to requirements.txt:**
```
pygame==2.5.2
pytmx==3.32  # Added for tilemap support
```

**Installation:**
```bash
pip install pytmx
```

### Step 4: Main Game Loop Integration
**Original Stardew Valley main.py:**
```python
class Game:
    def __init__(self):
        pygame.init()
        self.screen = pygame.display.set_mode((SCREEN_WIDTH,SCREEN_HEIGHT))
        # Simple game loop
    
    def run(self):
        while True:
            # Basic event handling
            # Simple game update
```

**Integrated GameJam main.py:**
```python
class Game:
    def __init__(self, args):  # Added GameJam args
        pygame.init()
        
        # Added Docker display support
        if 'DISPLAY' not in os.environ:
            os.environ['DISPLAY'] = ':99'
            
        # Added GameJam integration variables
        self.args = args
        self.start_time = time.time()
        self.scores = [0, 0, 0, 0]
        
        # Preserved Stardew Valley game logic
        self.level = Level()
    
    def run(self):
        running = True
        while running:
            # Added GameJam event handling
            # Added scoring system
            # Preserved Stardew Valley game loop
            self.level.run(dt)
            
            # Added GameJam result output
        
        # Added GameJam JSON result format
        result = {"scores": self.scores, "winner": ..., "meta": ...}
        print("RESULT:", json.dumps(result))
```

### Step 5: Mobile Controls Integration
**Modified player.py input method:**
```python
def input(self):
    # Added mobile controls import
    try:
        from mobile_controls import get_player_mobile_input
        mobile_available = True
    except ImportError:
        mobile_available = False
        
    # Original keyboard controls
    if playerInput[pygame.K_w] or mobile_input['up']:  # Added mobile_input
        self.direction.y = -1
        self.status = 'up'
    
    # Added mobile action support
    if playerInput[pygame.K_SPACE] or mobile_input['action']:
        self.timers['toolUse'].activate()
```

### Step 6: Docker Integration
**Updated Dockerfile:**
```dockerfile
FROM python:3.11-slim

# System deps for pygame + virtual display
RUN apt-get update && apt-get install -y --no-install-recommends \
    xvfb libsdl2-2.0-0 libsdl2-image-2.0-0 libsdl2-mixer-2.0-0 \
    libsdl2-ttf-2.0-0 libgl1 && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy requirements and install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy all game files (updated from just main.py + mobile_controls.py)
COPY *.py .
COPY graphics/ ./graphics/
COPY map/ ./map/

# Set display for virtual framebuffer
ENV DISPLAY=:99

# Run Xvfb in background and execute the game
CMD ["bash", "-c", "Xvfb :99 -screen 0 640x360x24 & sleep 1 && python main.py --players 1 --seed 123 --mode jam"]
```

### Step 7: Manifest Configuration
**Updated manifest.json:**
```json
{
  "id": "mg-bored-game",
  "name": "Bored Game - Stardew Valley Style",
  "type": "pygame",
  "players": 1,
  "entry": "main.py"
}
```

## Integration Challenges & Solutions

### Challenge 1: File Path Conflicts
- **Problem**: Relative paths broke after file migration
- **Solution**: Systematic find-and-replace of all path references
- **Impact**: Required changes in 5 core files

### Challenge 2: Dependency Conflicts
- **Problem**: Stardew Valley used pytmx, GameJam didn't
- **Solution**: Added pytmx to requirements.txt
- **Impact**: Minimal - single dependency addition

### Challenge 3: Game Loop Architecture
- **Problem**: Different game loop structures
- **Solution**: Wrapped Stardew Valley's Level class within GameJam's Game class
- **Impact**: Preserved both architectures without major refactoring

### Challenge 4: Input System Integration
- **Problem**: Stardew Valley only supported keyboard input
- **Solution**: Modified input handling to check both keyboard and mobile controls
- **Impact**: Maintained original controls while adding mobile support

### Challenge 5: Scoring System
- **Problem**: Stardew Valley had no scoring, GameJam required JSON results
- **Solution**: Created scoring based on player inventory items
- **Impact**: Added real-time scoring without disrupting gameplay

## Key Integration Points

### 1. Preserved Stardew Valley Features
- ✅ Complete farming mechanics (hoe, axe, water tools)
- ✅ Crop growing system (corn, tomatoes)
- ✅ Tree chopping and apple collection
- ✅ Soil tilling and watering
- ✅ Player animation system
- ✅ Tilemap rendering
- ✅ Day/night cycle (sleep system)

### 2. Added GameJam Features
- ✅ Mobile controller support
- ✅ Docker containerization
- ✅ JSON result output
- ✅ Argument parsing (--players, --seed, --mode)
- ✅ Virtual display support
- ✅ Scoring system

### 3. Enhanced Features
- ✅ Menu system with controls guide
- ✅ Fullscreen/windowed toggle
- ✅ Mouse scroll wheel tool switching with menu modes
- ✅ Clickable UI elements
- ✅ Unlimited playtime
- ✅ Mouse hover targeting with red tile highlighting
- ✅ Complete farming system (till, plant, water)
- ✅ Seed inventory management
- ✅ Crop protection system
- ✅ Tool/seed menu switching (Q key)
- ✅ Mode indicator display
- ✅ Precise mouse click targeting

## Testing & Validation

### Functionality Tests
```bash
# Test basic game launch
python main.py

# Test with GameJam arguments
python main.py --players 1 --seed 123 --mode jam

# Test Docker build
docker build -t bored-game .
docker run bored-game
```

### Integration Validation
- ✅ Game launches successfully
- ✅ Mobile controls work alongside keyboard
- ✅ Scoring system tracks inventory correctly
- ✅ JSON results output properly formatted
- ✅ Docker container runs without errors
- ✅ All Stardew Valley mechanics preserved

## Final Architecture

```
GameJamRepo/
├── main.py (GameJam wrapper + Stardew Valley integration)
├── level.py (Stardew Valley core game logic)
├── player.py (Enhanced with mobile controls)
├── [other Stardew Valley files] (Path-corrected)
├── mobile_controls.py (GameJam mobile system)
├── graphics/ (Stardew Valley assets)
├── map/ (Stardew Valley tilemap)
├── Dockerfile (Updated for full integration)
├── requirements.txt (Combined dependencies)
└── manifest.json (GameJam metadata)
```

## Post-Integration Enhancements (Added After Initial Integration)

### Advanced Input System
- **Menu Mode System**: Q key switches between tool menu and seed menu
- **Smart Scroll Wheel**: Cycles through current menu (tools OR seeds)
- **Mouse Targeting**: Left click = use tool, Right click = plant seed
- **Hover Feedback**: Red tile highlighting shows target location
- **Mode Indicator**: Bottom-right display shows "TOOL MODE" or "SEED MODE"

### Complete Farming Implementation
- **Seed System**: Player starts with 10 corn seeds, planting consumes inventory
- **Soil Protection**: Planted crops cannot be accidentally untilled
- **Tool Specialization**: 
  - Hoe: Tills soil
  - Axe: Chops trees + untills empty soil only
  - Water: Waters planted crops (no longer untills)
- **Soil States**: Farmable → Tilled → Planted → Watered

### Mouse Hover System Implementation
```python
# Added to soil.py
class SoilLayer:
    def __init__(self, allSprites):
        # Hover indicator
        self.hover_surf = pygame.Surface((TILE_SIZE, TILE_SIZE))
        self.hover_surf.set_alpha(100)
        self.hover_surf.fill((255, 0, 0))  # Red highlight
    
    def drawHover(self, screen, mousePos, camera_offset):
        """Draw hover indicator on farmable tile."""
        hovered_rect = self.getHoveredTile(mousePos)
        if hovered_rect:
            draw_rect = hovered_rect.copy()
            draw_rect.x -= camera_offset.x
            draw_rect.y -= camera_offset.y
            screen.blit(self.hover_surf, draw_rect)
```

### Mouse Coordinate System
```python
# Added to main.py mouse click handling
mouse_pos = pygame.mouse.get_pos()
# Convert screen coordinates to world coordinates
world_pos = (mouse_pos[0] + self.level.allSprites.offset.x, 
           mouse_pos[1] + self.level.allSprites.offset.y)
player.hitLocation = world_pos
```

## References

### Original Source Repositories

#### Stardew Valley Clone
- **Repository**: [Clear Code - Stardew Valley in Python](https://github.com/clear-code-projects/Stardew-valley-remake)
- **Tutorial Series**: [YouTube - Creating Stardew Valley in Python](https://www.youtube.com/playlist?list=PLsk-HSGFjnaGe7E4Evai6zx4XHAyIqROo)
- **Author**: Clear Code
- **License**: Educational/Tutorial purposes
- **Description**: Complete Stardew Valley clone implementation using pygame and pytmx
- **Key Features**: Farming mechanics, tilemap system, player animations, tool system

#### GameJam Framework
- **Repository**: [Amazon Q Developer - GameJam Framework](https://github.com/aws-samples/amazon-q-developer-cli-autocomplete-sample)
- **Platform**: Amazon Q Developer
- **Purpose**: Template-based minigame development system
- **Key Features**: Mobile controls, Docker containerization, JSON result output
- **Architecture**: Modular template system for rapid game development

### Additional Resources

#### Dependencies
- **pygame**: [https://pygame.org/](https://pygame.org/)
- **pytmx**: [https://github.com/bitcraft/PyTMX](https://github.com/bitcraft/PyTMX)
- **Tiled Map Editor**: [https://www.mapeditor.org/](https://www.mapeditor.org/)

#### Documentation
- **Docker**: [https://docs.docker.com/](https://docs.docker.com/)
- **Python argparse**: [https://docs.python.org/3/library/argparse.html](https://docs.python.org/3/library/argparse.html)

### Attribution
This integration project combines educational resources from Clear Code's Stardew Valley tutorial series with Amazon Q Developer's GameJam framework to demonstrate cross-platform game development and containerization techniques.