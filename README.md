# Poko Parcel Express

A colorful 3D arcade delivery game set in a procedurally generated pastel toy city. Race through canal-side streets, cross wooden bridges, follow road guidance, and deliver parcels to customers before time runs out.

**[Play the Game](https://nihent.github.io/Courier-Field/)**

## Features

- **3D Isometric City:** Explore a stylized city built with Three.js.
- **Parcel Delivery Gameplay:** Deliver parcels to customers in the correct order.
- **Driving Mechanics:** Accelerate, brake, steer, drift, and use turbo boosts.
- **Delivery Challenges:** Handle different parcel types and delivery conditions.
- **Progression System:** Unlock districts, earn coins and stars, and complete quests.
- **Garage & Customization:** Purchase and select vehicles and vehicle toppers.
- **HUD & Minimap:** Track delivery progress, time, and your next destination.
- **Responsive Controls:** Keyboard and mobile touch controls.
- **Audio:** In-game music and sound effects.

## Controls

| Key | Action |
|---|---|
| W / ↑ | Accelerate |
| S / ↓ | Brake / Reverse |
| A / ← | Steer Left |
| D / → | Steer Right |
| Space | Deliver Parcel |
| Shift | Turbo Boost |
| Q / H | Horn |
| P / Esc | Pause |
| R | Restart |
| M | Toggle Sound |
| G | Open Garage |
| J | Open Quests |

Mobile devices support on-screen touch controls.

## Getting Started

### Requirements

- Bun or Node.js
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/nihent/Courier-Field.git
cd Courier-Field
```

Install dependencies:

```bash
bun install
```

Start the development server:

```bash
bun run dev
```

Open `http://localhost:3000` in your browser.

### Using npm

```bash
npm install
npm run dev
```

## Available Scripts

| Command | Description |
|---|---|
| `bun run dev` | Start development server |
| `bun run build` | Build production application |
| `bun run preview` | Preview production build |
| `bun run lint` | Run TypeScript checks |
| `bun run clean` | Remove generated files |

## Tech Stack

- React 19
- TypeScript
- Three.js
- Vite
- Tailwind CSS 4
- Motion
- Lucide React

## Project Structure

```text
.
├── src/
│   ├── components/
│   │   ├── GameCanvas.tsx
│   │   ├── GameHud.tsx
│   │   ├── GarageShopModal.tsx
│   │   ├── QuestsRulesModal.tsx
│   │   ├── StatusModal.tsx
│   │   └── TitleOverlay.tsx
│   ├── game/
│   │   ├── audio.ts
│   │   ├── proceduralCity.ts
│   │   ├── progression.ts
│   │   ├── rules.ts
│   │   └── types.ts
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── index.html
├── package.json
└── vite.config.ts
```

## Deployment

The project is configured for GitHub Pages using the Vite base path:

```text
/Courier-Field/
```

Build the application:

```bash
bun run build
```

Deploy the generated `dist/` directory to GitHub Pages.

## License

The application source contains an Apache-2.0 SPDX license identifier. Refer to the repository for licensing details.
