# Prayush Adventure - Save the Koalas!

A Metal Slug-style action platformer built with Phaser 3.

## Play the Game

Open `public/index.html` in your browser to play locally.

## Features

- **4 Unique Stages**: Forest, City, Volcano, and Fortress
- **Hero**: Prayush, a brave brown boy on a mission to save koalas
- **Enemies**: Robots, Drones, Tanks, and a Final Boss
- **Shop System**: Buy superpowers with collected coins
- **Superpowers**:
  - Rapid Fire - Shoot faster
  - Shield - Block one hit
  - Super Jump - Jump higher
  - Mega Blast - Powerful special attack
- **Save/Load**: Progress automatically saved to browser

## Controls

| Key | Action |
|-----|--------|
| Arrow Keys / WASD | Move |
| Space / W / Up | Jump |
| X | Shoot |
| Z | Special Attack (Mega Blast) |
| ESC | Pause |

## Deploy to Vercel

### Option 1: Vercel CLI
```bash
npm i -g vercel
cd prayush-adventure
vercel
```

### Option 2: GitHub + Vercel
1. Push this folder to a GitHub repository
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Deploy!

### Option 3: Drag & Drop
1. Go to [vercel.com](https://vercel.com)
2. Drag the `public` folder to deploy

## Tech Stack

- **Engine**: Phaser 3.70
- **Language**: Vanilla JavaScript
- **Graphics**: Procedurally generated pixel art
- **Storage**: LocalStorage for save data

## Project Structure

```
prayush-adventure/
├── public/
│   └── index.html    # Complete game
├── package.json
├── vercel.json       # Vercel config
└── README.md
```

Enjoy saving the koalas!
