# 🌾 Farming Simulator

A simple farming simulator game where you manage crops, animals, and resources on your farm.

## Features

- Plant and harvest crops
- Raise and care for animals
- Manage resources (water, fertilizer, money)
- Day/night cycle
- Weather system
- Sell produce for profit

## Technologies

- **Language:** Python
- **Framework:** Pygame (game engine)
- **Database:** SQLite (save game data)

## How to Run

```bash
# Install dependencies
pip install -r requirements.txt

# Run the game
python main.py
```

## Project Structure

```
farming-simulator/
├── main.py              # Game entry point
├── game/
│   ├── __init__.py
│   ├── farm.py          # Farm management
│   ├── crop.py          # Crop mechanics
│   ├── animal.py        # Animal mechanics
│   └── weather.py       # Weather system
├── ui/
│   ├── __init__.py
│   ├── screen.py        # Display rendering
│   └── menu.py          # Menu system
├── assets/              # Images, sounds, sprites
├── saves/               # Game save files
├── requirements.txt
└── README.md
```

## License

MIT
