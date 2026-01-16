# Retro Space Invaders

A classic retro Space Invaders game built with HTML5 Canvas and vanilla JavaScript.

## Features

- Classic Space Invaders gameplay
- Player ship with smooth movement and shooting
- Enemy waves that move in formation
- Collision detection system
- Score tracking
- Lives system (3 lives)
- Progressive difficulty (levels increase enemy speed)
- Retro pixel-art aesthetic
- Game over and restart functionality

## How to Play

1. Open `index.html` in a web browser
2. Press **SPACE** to start the game
3. Use **← →** arrow keys or **A D** keys to move your ship
4. Press **SPACE** to shoot
5. Destroy all enemies to advance to the next level
6. Avoid letting enemies reach the bottom or collide with your ship
7. Game over when you run out of lives

## Controls

- **← →** or **A D**: Move ship left/right
- **SPACE**: Shoot bullets
- **SPACE** (on menu/game over): Start/Restart game

## Scoring

- Different enemy types are worth different points:
  - Red enemies: 10 points
  - Yellow enemies: 20 points
  - Cyan enemies: 30 points

## Project Structure

```
retro-space-defenders/
├── index.html          # Main HTML file
├── css/
│   └── style.css      # Game styling
├── js/
│   ├── game.js        # Main game loop and initialization
│   ├── player.js      # Player ship logic
│   ├── enemy.js       # Enemy logic and wave management
│   ├── bullet.js      # Bullet physics
│   └── utils.js       # Utility functions (collision detection, etc.)
└── README.md          # Project documentation
```

## Technical Details

- Pure HTML5 Canvas rendering
- Vanilla JavaScript (no dependencies)
- Object-oriented design with classes
- AABB collision detection
- RequestAnimationFrame for smooth animation
- State management for menu/playing/game over states

## Browser Compatibility

Works in all modern browsers that support HTML5 Canvas and ES6 classes.

## License

Free to use and modify.
# retro-space-defenders
