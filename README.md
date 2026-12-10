# Guess My Number! 🔢

A simple number guessing game that runs in your browser. The game picks a secret number between 1 and 20, and you try to find it using the hints it gives you.

**Live demo:** [guess-number-mhdxo.vercel.app](https://guess-number-mhdxo.vercel.app)

## How to Play

1. Type a number between **1 and 20** and press **Check**.
2. If your guess is too low, the background turns **blue** and a ⬇ appears. If it is too high, the background turns **red** and a ⬆ appears.
3. Every wrong guess costs you **1 point** from your score, which starts at **20**.
4. When you guess correctly, the background turns **green**, the secret number is revealed, your score goes up by 1 (up to a maximum of 20), your highscore increases, and a new secret number is picked.
5. If your score reaches **0**, it's Game Over and the game resets.

## Features

- Random secret number between 1 and 20
- Instant feedback with hints and changing background colors
- Score system that starts at 20 and goes down with each wrong guess
- Highscore counter that counts your correct guesses
- Score and highscore are saved in the browser with `localStorage`, so they survive a page reload
- Input validation: only numbers from 1 to 20 are accepted
- Lightweight, with no dependencies and no installation needed

## Getting Started

### Run locally

1. Clone the repository with `git clone https://github.com/mhdxo-66/Guess-Number.git`
2. Go into the project folder with `cd Guess-Number`
3. Open the project files inside the `Sources` folder, then open `index.html` in your browser.

You can also serve it with a local server, for example `python -m http.server 8000`, and then visit `http://localhost:8000`.

### Deploy

The project is deployed on [Vercel](https://vercel.com). To deploy your own copy, import the repository into Vercel and deploy it as a static site.

## Project Files

- `index.html` contains the page structure
- `styles.css` contains the styling
- `scripts.js` contains the game logic and the `localStorage` handling
- `Guess-Number.png` is the favicon

## Tech Stack

- HTML
- CSS
- Vanilla JavaScript

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to open an [issue](https://github.com/mhdxo-66/Guess-Number/issues) or submit a pull request.

## Author

Made by [mhdxo-66](https://github.com/mhdxo-66).

If you like this project, consider giving it a ⭐ on GitHub.
