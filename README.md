# ModelY-EG Jersey Wrap

A React component that displays an interactive sports jersey wrap inspired by the EG United design with vibrant green and blue colors, featuring customizable jersey numbers.

## Features

- 🎨 **Vibrant Design**: Gradient colors with green and blue theme
- ⚽ **Soccer Theme**: Includes soccer ball emblem and team branding
- 🎯 **Customizable Numbers**: Easy to change jersey numbers
- 📱 **Responsive**: Works on mobile and desktop devices
- ✨ **Interactive**: Hover effects and smooth animations

## Component Props

```jsx
<JerseyWrap 
  number="J30"      // Left sleeve number
  variant="J24"     // Right sleeve number
/>
```

## Project Structure

```
src/
├── components/
│   └── JerseyWrap.jsx       # Main jersey component
├── styles/
│   └── JerseyWrap.css       # Component styling
├── App.jsx                  # Main app component
├── App.css                  # App styles
└── index.js                 # Entry point
```

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

## Build

```bash
npm run build
```

## Styling Highlights

- **Main Jersey**: Gradient background with green-to-blue transition
- **Central Crest**: Shield-shaped element with EG branding
- **Sleeves**: Customizable numbered sections
- **Shorts**: Complementary bottom section with accent lines
- **Glow Effects**: Box shadows for depth and visual appeal

## Customization

You can easily customize:
- Jersey numbers (pass different props)
- Color scheme (modify CSS gradients)
- Size (adjust CSS dimensions)
- Add player names or additional details

Enjoy your EG United jersey wrap! ⚽🟢🔵
