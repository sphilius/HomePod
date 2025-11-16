# CLAUDE.md - AI Assistant Development Guide

**Project:** HomePod Voice Assistant
**Last Updated:** 2025-11-16
**Purpose:** Guide for AI assistants working on this codebase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Directory Structure](#directory-structure)
4. [Code Conventions](#code-conventions)
5. [Development Workflows](#development-workflows)
6. [App Development Guide](#app-development-guide)
7. [API Integration Patterns](#api-integration-patterns)
8. [Common Tasks](#common-tasks)
9. [Testing Guidelines](#testing-guidelines)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### What is HomePod?

HomePod is a Raspberry Pi-based voice assistant with:
- Pygame-based GUI with circular app launcher
- Voice control via OpenAI Assistant API
- 8 integrated applications (weather, sports, Spotify, etc.)
- Text-to-speech responses
- Touch/click navigation

### Technology Stack

- **UI Framework:** Pygame
- **Voice Input:** RealtimeSTT
- **AI Backend:** OpenAI Assistant API
- **TTS:** OpenAI TTS API
- **Language:** Python 3.x
- **Platform:** Raspberry Pi (Linux)

### Target Hardware

- Raspberry Pi (any model with display support)
- Touchscreen display (1080x1080 recommended)
- Microphone for voice input
- Speaker for audio output
- Internet connection required

---

## Architecture

### System Components

```
┌─────────────────────────────────────────────┐
│            main_pod.py (Entry)              │
│         Fullscreen Pygame Window            │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         home_screen.py (Main UI)            │
│  ┌──────────────┐      ┌─────────────────┐ │
│  │ UI Thread    │      │ Voice Thread    │ │
│  │ - App Circles│      │ - STT Recording │ │
│  │ - Background │      │ - AI Processing │ │
│  │ - Events     │      │ - TTS Playback  │ │
│  └──────────────┘      └─────────────────┘ │
└──────────────────┬──────────────────────────┘
                   │
    ┌──────────────┼──────────────┐
    │              │              │
┌───▼────┐   ┌─────▼─────┐   ┌──▼──────┐
│assist.py│   │ tools.py  │   │ Apps    │
│         │   │           │   │ 1-8     │
│ OpenAI  │   │ Commands  │   │         │
│ TTS     │   │ Weather   │   │ Modules │
└────┬────┘   │ Search    │   └─────────┘
     │        │ Spotify   │
     │        └─────┬─────┘
     │              │
     │         ┌────▼─────┐
     └────────►│ spot.py  │
               │ Spotify  │
               │ API      │
               └──────────┘
```

### Threading Model

**UI Thread:**
- Handles Pygame event loop
- Renders background and app circles
- Responds to mouse/touch events
- Only draws when `idle_event` is set

**Voice Thread:**
- Runs `run_voice_assistant()` continuously
- Listens for wake words ("jarvis", "alexa")
- Processes speech-to-text
- Sends queries to OpenAI Assistant
- Plays TTS responses
- Sets/clears `draw_event` and `idle_event` for UI coordination

### Data Flow

1. **Voice Input Flow:**
   ```
   User Speech → RealtimeSTT → Wake Word Check →
   OpenAI Assistant → Command Parser → Action/TTS
   ```

2. **App Launch Flow:**
   ```
   Click Event → Circle Detection → Dynamic Import →
   App Module run() → Return to Home
   ```

3. **Command Flow:**
   ```
   Voice Command → assist.ask_question_memory() →
   Response with # delimiter → tools.parse_command() →
   External API/Action
   ```

---

## Directory Structure

```
HomePod/
├── main_pod.py              # Fullscreen entry point
├── home_screen.py           # Main UI and app launcher
├── assist.py                # OpenAI integration
├── tools.py                 # Command parser
├── spot.py                  # Spotify API wrapper
├── pvporcupine.py           # Wake word detection (EMPTY - TODO)
├── sample.env               # Environment template
├── README.md                # User documentation
├── UPDATES.md               # Status report (this doc's companion)
├── CLAUDE.md                # This file
│
├── apps/                    # Application modules
│   ├── app_1/               # Weather app
│   │   ├── app_1.py         # App code
│   │   ├── app_1.png        # Home screen icon
│   │   ├── themes/          # Weather themes
│   │   │   ├── sunny/
│   │   │   ├── stormy/
│   │   │   └── partlycloudy/
│   │   └── *.ttf            # App-specific fonts
│   │
│   ├── app_2/               # Analog clock
│   ├── app_3/               # Smart home (BROKEN - missing samsung.py)
│   ├── app_4/               # Spotify player
│   ├── app_5/               # Stock ticker
│   ├── app_6/               # Timer
│   ├── app_7/               # News headlines
│   └── app_8/               # Sports scores
│
└── resources/               # Shared assets
    ├── background.jpg       # Main background
    ├── back.png            # Back button image
    ├── fonts/              # Shared fonts
    │   └── good-times/
    ├── spotify/            # Spotify UI assets
    └── weather/            # Weather assets
```

---

## Code Conventions

### File Naming

- **Core modules:** `snake_case.py` (e.g., `home_screen.py`)
- **App modules:** `app_N/app_N.py` where N is 1-8
- **App icons:** `app_N.png` (matches module name)
- **Assets:** `descriptive_name.png/jpg`

### Function Naming

- **Public functions:** `snake_case()` (e.g., `get_weather()`)
- **Private functions:** `snake_case()` (no leading underscore convention used)
- **App entry point:** Always `run(screen)` - **CRITICAL**

### Variable Naming

- **Constants:** `UPPER_SNAKE_CASE` (e.g., `BACK_BUTTON_RADIUS`)
- **Variables:** `snake_case` (e.g., `current_time`)
- **Colors:** Named constants (e.g., `WHITE = (255, 255, 255)`)

### Import Conventions

```python
# Standard library first
import pygame
import math
import sys
import os
import time

# Third-party libraries
import requests
from bs4 import BeautifulSoup
from dotenv import load_dotenv

# Local modules
import assist
import tools
import spot
```

### Environment Variables

All API keys and configuration must use `.env` file:

```python
from dotenv import load_dotenv
import os

load_dotenv()

api_key = os.getenv('API_KEY_NAME')
```

**Never hardcode API keys in source files** (violation exists in `app_7.py` - needs fix)

### Screen Dimensions

Apps should support variable screen sizes:

```python
def run(screen):
    screen_width, screen_height = screen.get_size()
    CENTER = (screen_width // 2, screen_height // 2)
    # Use relative positioning, not hardcoded pixels
```

---

## Development Workflows

### Adding a New App

1. **Create app directory:**
   ```bash
   mkdir -p apps/app_N
   cd apps/app_N
   ```

2. **Create app module** (`app_N.py`):
   ```python
   import pygame
   import math
   import sys

   def run(screen):
       """Main entry point - MUST be named 'run' with 'screen' parameter"""
       # Get screen dimensions
       screen_width, screen_height = screen.get_size()
       CENTER = (screen_width // 2, screen_height // 2)

       # Setup (colors, fonts, images)
       WHITE = (255, 255, 255)
       BACK_BUTTON_POS = (CENTER[0], screen_height - 100)
       BACK_BUTTON_RADIUS = 40

       # Load back button
       back_button_image = pygame.image.load('./resources/back.png')
       back_button_image = pygame.transform.scale(
           back_button_image,
           (2 * BACK_BUTTON_RADIUS, 2 * BACK_BUTTON_RADIUS)
       )

       running = True
       while running:
           # Event handling
           for event in pygame.event.get():
               if event.type == pygame.QUIT:
                   pygame.quit()
                   sys.exit()
               elif event.type == pygame.MOUSEBUTTONDOWN:
                   # Check back button click
                   if math.hypot(event.pos[0] - BACK_BUTTON_POS[0],
                                event.pos[1] - BACK_BUTTON_POS[1]) <= BACK_BUTTON_RADIUS:
                       return  # Return to home screen

           # Drawing
           screen.fill((0, 0, 0))  # or blit background
           # ... draw your app content ...
           screen.blit(back_button_image,
                      (BACK_BUTTON_POS[0] - BACK_BUTTON_RADIUS,
                       BACK_BUTTON_POS[1] - BACK_BUTTON_RADIUS))

           pygame.display.flip()

   if __name__ == "__main__":
       # Test mode
       pygame.init()
       screen = pygame.display.set_mode((1080, 1080))
       run(screen)
       pygame.quit()
   ```

3. **Create app icon** (`app_N.png`):
   - Resolution: 200x200 pixels minimum
   - Format: PNG with transparency
   - Place in `apps/app_N/` directory

4. **Update home screen** (if adding 9th app):
   - Modify `NUM_CIRCLES` in `home_screen.py`
   - Adjust layout calculations

### Modifying Existing App

1. **Read the app code first** to understand structure
2. **Test in standalone mode** using `if __name__ == "__main__"` block
3. **Preserve the `run(screen)` signature** - do not change
4. **Maintain back button functionality** - users must be able to return home
5. **Handle screen size dynamically** - don't assume 1080x1080

### Adding Voice Commands

1. **Update OpenAI Assistant instructions** (via OpenAI platform):
   - Add command to assistant's knowledge
   - Define response format: `response#command-args`

2. **Add parser in `tools.py`**:
   ```python
   def parse_command(command):
       if "your_command" in command:
           # Extract arguments if needed
           arg = command.split("-")[1] if "-" in command else None
           # Perform action
           result = your_function(arg)
           # Optional: speak result
           response = assist.ask_question_memory(f"System: {result}")
           assist.TTS(response)
   ```

3. **Test with voice input** and verify command parsing

### Adding External API Integration

1. **Add API key to `sample.env`**:
   ```
   YOUR_API_KEY=your_key_here
   ```

2. **Load in your module**:
   ```python
   from dotenv import load_dotenv
   import os

   load_dotenv()
   api_key = os.getenv('YOUR_API_KEY')
   ```

3. **Add error handling**:
   ```python
   def api_call():
       try:
           response = requests.get(url, params={'api_key': api_key})
           if response.status_code == 200:
               return response.json()
           else:
               print(f"API error: {response.status_code}")
               return None
       except Exception as e:
           print(f"Network error: {e}")
           return None
   ```

---

## App Development Guide

### Required Elements

Every app MUST have:

1. **`run(screen)` function** - Entry point called by home screen
2. **Back button** - To return to home screen
3. **Event loop** - Handle QUIT and MOUSEBUTTONDOWN events
4. **Return mechanism** - `return` statement to exit app

### Recommended Elements

Apps SHOULD have:

1. **Standalone test mode** - `if __name__ == "__main__"` block
2. **Responsive layout** - Use `screen.get_size()`, not hardcoded dimensions
3. **Error handling** - Try/except for network calls and file operations
4. **Loading states** - Visual feedback for long operations
5. **Custom fonts** - Match app aesthetic
6. **Background image** - Visual consistency

### UI Patterns

**Back Button Standard:**
```python
BACK_BUTTON_POS = (CENTER[0], screen_height - 100)
BACK_BUTTON_RADIUS = 40
back_button_image = pygame.image.load('./resources/back.png')
back_button_image = pygame.transform.scale(
    back_button_image,
    (2 * BACK_BUTTON_RADIUS, 2 * BACK_BUTTON_RADIUS)
)

def draw_back_button():
    top_left = (BACK_BUTTON_POS[0] - BACK_BUTTON_RADIUS,
                BACK_BUTTON_POS[1] - BACK_BUTTON_RADIUS)
    screen.blit(back_button_image, top_left)

# In event loop:
if math.hypot(event.pos[0] - BACK_BUTTON_POS[0],
              event.pos[1] - BACK_BUTTON_POS[1]) <= BACK_BUTTON_RADIUS:
    return
```

**Fade Animation Pattern:**
```python
alpha = 0
fade_in = True
fade_speed = 5

if fade_in:
    alpha += fade_speed
    if alpha >= 255:
        alpha = 255
        fade_in = False

surface.set_alpha(alpha)
```

**Text Wrapping Pattern:**
```python
def wrap_text(text, font, max_width):
    words = text.split(' ')
    lines = []
    current_line = ""

    for word in words:
        test_line = current_line + word + " "
        if font.size(test_line)[0] <= max_width:
            current_line = test_line
        else:
            lines.append(current_line.strip())
            current_line = word + " "

    lines.append(current_line.strip())
    return lines
```

### Performance Considerations

- **Load resources once** - Load images/fonts outside the main loop
- **Limit API calls** - Cache data, use intervals (e.g., 5-minute weather updates)
- **Optimize redraws** - Only update changed regions if possible
- **Target frame rate** - 30 FPS for smooth UI, 60 FPS for animations
- **Memory management** - Unload large images when returning to home

---

## API Integration Patterns

### OpenAI Assistant

```python
import assist

# Ask a question with memory
response = assist.ask_question_memory("What's the weather?")

# Response format: "spoken_text#command-args"
speech = response.split('#')[0]
command = response.split('#')[1] if len(response.split('#')) > 1 else None

# Text-to-speech
assist.TTS(speech)

# Parse command
if command:
    tools.parse_command(command)
```

### Spotify Integration

```python
import spot

# Get current track
info = spot.get_current_playing_info()
if info:
    print(f"{info['artist']} - {info['title']}")
    album_cover_url = info['album_cover']

# Playback control
spot.start_music()
spot.stop_music()
spot.skip_to_next()
spot.skip_to_previous()
```

### Weather API

```python
import requests
from dotenv import load_dotenv
import os

load_dotenv()
api_key = os.getenv('WEATHER_API_KEY')
city = os.getenv('WEATHER_CITY')
url = f"http://api.weatherapi.com/v1/current.json?key={api_key}&q={city}"

response = requests.get(url)
if response.status_code == 200:
    data = response.json()
    temp = data['current']['temp_f']
    condition = data['current']['condition']['text']
```

### Web Scraping (Sports Example)

```python
import requests
from bs4 import BeautifulSoup

url = 'https://www.foxsports.com/scores'
response = requests.get(url)

if response.status_code == 200:
    soup = BeautifulSoup(response.text, 'html.parser')
    sport_div = soup.find('div', id='sport_NBA')
    games = sport_div.find_all('a', class_='score-chip')
    # Extract data...
```

---

## Common Tasks

### Reading Environment Variables

```python
from dotenv import load_dotenv
import os

load_dotenv()

# Single value
api_key = os.getenv('API_KEY')

# Comma-separated list
symbols = os.getenv('STOCK_SYMBOLS').split(',')

# With default value
city = os.getenv('WEATHER_CITY', 'Chicago')
```

### Loading and Scaling Images

```python
# Load and scale
image = pygame.image.load('./path/to/image.png')
image = pygame.transform.scale(image, (width, height))

# From URL
response = requests.get(image_url)
image = pygame.image.load(BytesIO(response.content))
image = pygame.transform.scale(image, (width, height))
```

### Custom Font Loading

```python
def load_custom_font(path, size):
    try:
        return pygame.font.Font(path, size)
    except Exception as e:
        print(f"Failed to load font: {e}")
        return pygame.font.Font(None, size)  # Fallback to default

font = load_custom_font('./path/to/font.ttf', 48)
```

### Click Detection on Circular Buttons

```python
import math

button_center = (x, y)
button_radius = 50

# In event loop:
if event.type == pygame.MOUSEBUTTONDOWN:
    distance = math.hypot(event.pos[0] - button_center[0],
                         event.pos[1] - button_center[1])
    if distance <= button_radius:
        # Button clicked
        handle_click()
```

### Timed Updates

```python
import time

update_interval = 300  # 5 minutes in seconds
next_update_time = time.time()

# In main loop:
current_time = time.time()
if current_time >= next_update_time:
    data = fetch_fresh_data()
    next_update_time = current_time + update_interval
```

---

## Testing Guidelines

### Testing Individual Apps

```bash
# Run app in standalone mode
python apps/app_N/app_N.py
```

Each app should have a `__main__` block:

```python
if __name__ == "__main__":
    pygame.init()
    screen = pygame.display.set_mode((1080, 1080))
    pygame.display.set_caption("App Name")
    run(screen)
    pygame.quit()
```

### Testing Voice Commands

1. Run home screen: `python home_screen.py`
2. Say wake word: "Jarvis" or "Alexa"
3. Speak command
4. Verify:
   - Speech recognition accuracy
   - AI response correctness
   - TTS playback
   - Command execution (if applicable)

### Testing on Raspberry Pi

```bash
# Windowed mode (for testing)
python home_screen.py

# Fullscreen mode (production)
python main_pod.py

# Check for errors
tail -f /var/log/syslog  # or wherever Python errors go
```

### Manual Test Checklist

- [ ] App launches from home screen
- [ ] Back button returns to home
- [ ] App responds to clicks/touches
- [ ] Images load correctly
- [ ] Fonts render properly
- [ ] API calls work (with internet)
- [ ] Handles API failures gracefully
- [ ] No crashes during normal use
- [ ] Performance is acceptable (no lag)
- [ ] Memory doesn't leak over time

---

## Troubleshooting

### Common Issues

**App won't launch from home screen:**
- Check `run(screen)` function exists
- Verify app module can be imported
- Check for syntax errors: `python -m py_compile apps/app_N/app_N.py`

**Import errors:**
- Missing dependencies: Create `requirements.txt`
- Wrong Python version: Requires Python 3.x
- Module not found: Check file paths and PYTHONPATH

**API failures:**
- Check `.env` file exists and has correct keys
- Verify `load_dotenv()` is called
- Check internet connection
- Verify API key validity

**Image not loading:**
- Check file path (relative to project root)
- Verify image file exists
- Check file permissions
- Ensure image format is supported (PNG, JPG)

**Font not loading:**
- Check font file path
- Verify .ttf/.otf file exists
- Use fallback font if custom font fails

**Voice assistant not responding:**
- Check microphone permissions
- Verify OpenAI API key in `.env`
- Check ASSISTANT_ID and THREAD_ID are set
- Test with simple command first

**App 3 (Smart Home) crashes:**
- Known issue: `samsung.py` module missing
- Workaround: Don't click App 3 until implemented
- Fix: Create `samsung.py` with SmartThings integration

### Debugging Tips

**Enable debug output:**
```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

**Print to console:**
```python
print(f"Debug: variable = {variable}")
```

**Check Pygame errors:**
```python
try:
    image = pygame.image.load(path)
except pygame.error as e:
    print(f"Failed to load image: {e}")
```

**Test API calls separately:**
```python
# Create test script
import requests
response = requests.get(url)
print(response.status_code)
print(response.json())
```

### Known Issues

1. **pvporcupine.py is empty** - Wake word detection not implemented
2. **samsung.py missing** - Smart home app (App 3) will crash
3. **News API key exposed** - Security issue in app_7.py line 11
4. **No requirements.txt** - Dependencies not documented
5. **Spotify code duplicated** - In spot.py and app_4/app_4.py

See `UPDATES.md` for detailed status and remediation plans.

---

## Key Points for AI Assistants

### When Adding Features

1. **Always check existing patterns** - Look at similar apps first
2. **Use environment variables** - Never hardcode secrets
3. **Test standalone** - Verify app works before integration
4. **Maintain back button** - Users must be able to exit
5. **Handle errors gracefully** - Network failures are common
6. **Document changes** - Update this file and UPDATES.md

### When Debugging

1. **Test app standalone** - Isolate the problem
2. **Check file paths** - Relative to project root
3. **Verify API keys** - Common source of failures
4. **Look at console output** - Errors often printed there
5. **Check recent git commits** - `git log` for context

### When Refactoring

1. **Don't break app signatures** - `run(screen)` is sacred
2. **Test after each change** - Incremental verification
3. **Update documentation** - Keep CLAUDE.md current
4. **Consider backward compatibility** - Existing apps depend on patterns
5. **Extract common code** - But maintain simplicity

### Code Review Checklist

- [ ] No hardcoded API keys or secrets
- [ ] Uses environment variables from `.env`
- [ ] Has `run(screen)` function signature
- [ ] Includes back button to return home
- [ ] Handles screen size dynamically
- [ ] Has error handling for network calls
- [ ] Has error handling for file operations
- [ ] Includes `__main__` block for testing
- [ ] Uses consistent naming conventions
- [ ] Follows existing code patterns
- [ ] No breaking changes to existing apps
- [ ] Documentation updated if needed

---

## Quick Reference

### File Locations

- **Core code:** Project root (`*.py`)
- **Apps:** `apps/app_N/app_N.py`
- **Icons:** `apps/app_N/app_N.png`
- **Shared images:** `resources/*.png/jpg`
- **Fonts:** `resources/fonts/` or `apps/app_N/*.ttf`
- **Config:** `sample.env` (copy to `.env`)

### Important Functions

- **App entry:** `run(screen)` in each app module
- **Voice query:** `assist.ask_question_memory(text)`
- **Text-to-speech:** `assist.TTS(text)`
- **Command parse:** `tools.parse_command(command)`
- **Spotify control:** `spot.start_music()`, `spot.stop_music()`, etc.

### Common Dimensions

- **Screen size:** Variable (use `screen.get_size()`)
- **Recommended:** 1080x1080
- **Back button radius:** 40-50 pixels
- **App icon size:** 200x200 pixels (scaled dynamically)
- **Back button position:** Bottom center, 100px from bottom

### Color Palette

```python
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
RED = (255, 0, 0)
GREEN = (0, 255, 0)
BLUE = (0, 0, 255)
```

---

## Version History

- **2025-11-16:** Initial CLAUDE.md created
  - Comprehensive codebase documentation
  - Development workflows defined
  - App development guide added
  - Troubleshooting section included

---

**For questions or clarifications, refer to:**
- This file (CLAUDE.md) for development guidelines
- UPDATES.md for project status and todos
- README.md for user installation instructions
- Individual app files for implementation examples

**Happy coding! 🎉**
