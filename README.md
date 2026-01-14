# Wheel of Random 🎯

A beautiful random name picker wheel built with Vue 3.

## Features

- 🎨 Colorful spinning wheel with smooth animations
- ➕ Add/remove entries easily by typing names in the input field
- 🎲 Random winner selection
- 📱 Responsive design
- ✨ Modern gradient UI

## Setup

### Option 1: Docker (Recommended)

1. Make sure Docker and Docker Compose are installed
2. Run the app:
```bash
docker-compose up -d
```
3. Open your browser and navigate to `http://localhost:8080`

To stop the app:
```bash
docker-compose down
```

### Option 2: Local Development

1. Install dependencies:
```bash
npm install
```

2. Run development server:
```bash
npm run dev
```

3. Open your browser and navigate to the URL shown in the terminal (typically `http://localhost:5173`)

## How to Use

1. Add names/entries using the input field on the right panel
2. Click the "SPIN!" button to spin the wheel
3. The winner will be displayed below the wheel
4. Use "Clear All" to remove all entries or "Add Samples" to add example names

## Build for Production

```bash
npm run build
```

The built files will be in the `dist` folder.

## Technologies

- Vue 3 (Composition API)
- Vite
- HTML5 Canvas
- CSS3 Animations
