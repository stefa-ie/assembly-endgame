# 🎮 Assembly: Endgame

A React + Vite word-guessing game where you must save the programming world from Assembly! Guess the hidden word within 8 attempts, or watch your favorite languages fall one by one. It demonstrates state management, conditional rendering, accessibility best practices, and playful UI interactions.

## ✨ Features

- Classic word-guessing gameplay with an on-screen keyboard
- 8 programming languages as "lives" — each wrong guess eliminates one (HTML → CSS → JavaScript → ... → Assembly)
- Visual feedback with skull overlays on eliminated languages
- Witty farewell messages when a language "dies"
- Confetti celebration when you win
- Reveals the word if you lose
- Full keyboard accessibility with ARIA live regions for screen readers
- Random words from a curated 480+ word list
- Clean, responsive dark-themed UI

## 🚀 Getting Started

Install dependencies:

```
npm install
```

Run the dev server:

```
npm run dev
```

Build for production:

```
npm run build
```

Preview the production build:

```
npm run preview
```

## 🗂️ Project Structure

- `App.jsx`: main game component with all game logic, state, and UI
- `languages.js`: list of programming languages with their brand colors
- `words.js`: curated word list for the game
- `utils.js`: helper functions (`getRandomWord`, `getFarewellText`)
- `index.jsx`: React entry point
- `index.css`: global styles and theming

## 🛠️ Customization

- Add or modify words in `words.js`
- Change the programming languages or their colors in `languages.js`
- Adjust farewell messages in `utils.js`
- Tweak styles and theming in `index.css`

## 🧰 Tech Stack

- React 18
- Vite
- clsx (conditional class names)
- react-confetti

## 🙌 Acknowledgements

Built as part of the Scrimba React course.
