# Flappy Bird - React Game

A complete Flappy Bird game built with React, featuring smooth animations, collision detection, and sound effects.

## Features

- 🎮 Smooth 60fps gameplay using requestAnimationFrame
- 🐦 Bird physics with gravity and rotation
- 🚧 Randomly generated pipes with gaps
- 💯 Score tracking system
- 🎯 Precise collision detection
- 🎨 Modern, polished UI with animations
- 🔊 Sound effects (flap, collision, score)
- 📱 Responsive design

## Installation

1. Install dependencies:
```bash
npm install
```

2. Add sound files (optional):
   - Place MP3 files in `public/assets/sounds/`:
     - `flap.mp3` - Bird jump sound
     - `collision.mp3` - Collision sound
     - `score.mp3` - Score point sound
   - See `public/assets/sounds/README.md` for details

3. Start the development server:
```bash
npm run dev
```

4. Build for production:
```bash
npm run build
```

## How to Play

- **Space** or **Click** to make the bird jump
- Navigate through the pipes without hitting them
- Score increases when you pass a pipe
- Game ends if you hit a pipe, ground, or go above the screen

## Project Structure

```
GameReactNew/
├── public/
│   └── assets/
│       └── sounds/          # Sound files (MP3)
├── src/
│   ├── components/
│   │   ├── Bird.jsx         # Bird component
│   │   ├── Pipe.jsx         # Pipe component
│   │   ├── Ground.jsx       # Ground component
│   │   ├── GameOver.jsx     # Game over screen
│   │   └── Game.jsx         # Main game logic
│   ├── styles/
│   │   ├── Bird.css
│   │   ├── Pipe.css
│   │   ├── Ground.css
│   │   ├── GameOver.css
│   │   └── Game.css
│   ├── config.js            # Game constants
│   ├── App.jsx
│   ├── App.css
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
└── vite.config.js
```

## Technologies

- React 18
- Vite
- CSS3 (Animations & Transitions)

## Game Configuration

All game constants are in `src/config.js`. You can adjust:
- Bird gravity and jump force
- Pipe speed and gap size
- Game dimensions
- Colors

Enjoy playing! 🎮

