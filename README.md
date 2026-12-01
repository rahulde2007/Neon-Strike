<div align="center">

# NEON STRIKE

### A high-speed air hockey showdown in a neon-lit arcade.

Play a fast, single-player air hockey match against a CPU opponent. NEON STRIKE combines Canvas-rendered gameplay, responsive pointer controls, arcade-style effects, and a first-to-seven scoring system.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Canvas API](https://img.shields.io/badge/Canvas-2D-1E1E1E?style=for-the-badge)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)

</div>

## About the Project

NEON STRIKE is a browser-based air hockey arcade game built with HTML, CSS, and vanilla JavaScript. Move your mallet across your half of the table, return the puck past the CPU, and race to seven points. The game draws its arena and action on an HTML Canvas, with neon styling, live match statistics, generated sound effects, and visual feedback for hits and goals.

## Project Preview

<div align="center">

![NEON STRIKE gameplay preview](<assets/Air Hockey Game.webp>)

</div>

## Key Features

- Single-player air hockey against a CPU-controlled opponent.
- Real-time table, puck, mallets, and effects rendered with Canvas 2D.
- Mouse and touch input for moving the player mallet, constrained to the player's half of the table.
- Puck movement with friction, wall rebounds, mallet collision response, and speed limits.
- CPU positioning that tracks the puck, estimates its path when it approaches, and occasionally makes a mistimed move.
- Match score and player/CPU statistics for best streak, top speed, and power hits.
- First-to-seven match format, with a goal display and a win/loss screen.
- Particle bursts, puck trails, sparks, screen shake, goal flashes, and a confetti celebration on a player victory.
- Puck speed increases after every two combined goals, up to a capped multiplier.
- Slow-motion presentation at game point, including a vignette, letterbox bars, and a game-point label.
- Synthesized sound effects through the Web Audio API; sound starts muted and can be toggled with **S**.
- Replay button after the match; **Space** also starts a new match from the game-over screen.

## Technologies Used

| Technology | Role |
| --- | --- |
| HTML5 | Provides the game canvas, score/stat panels, and game-over interface. |
| CSS3 | Defines the neon visual theme, responsive layout, overlays, and interface animations. |
| JavaScript (vanilla) | Implements game state, player input, CPU behavior, scoring, effects, and the animation loop. |
| Canvas 2D API | Renders the arena, puck, mallets, particles, and in-game visual effects. |
| Web Audio API | Generates hit, wall, goal, speed-up, slow-motion, and victory sounds in the browser. |
| Google Fonts (Orbitron and Rajdhani) | Supplies the typefaces used for the arcade interface. |
| Font Awesome 6.5 (CDN stylesheet) | Linked by the page; no Font Awesome icons are currently used in the interface. |

## Project Structure

```text
Neon Strike/
├── assets/
│   └── Air Hockey Game.webp
├── index.html
├── script.js
├── style.css
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser with Canvas 2D and Web Audio API support.
- Visual Studio Code is optional. No package installation or build step is required.
- An internet connection is needed to load the externally hosted fonts and Font Awesome stylesheet.

### Clone the repository

Replace the placeholders with your GitHub username and repository name:

```bash
git clone https://github.com/YOUR_USERNAME/REPOSITORY_NAME.git
cd REPOSITORY_NAME
```

### Open in Visual Studio Code

From the project directory, open the folder in VS Code:

```bash
code .
```

### Run the game

Open `index.html` directly in a modern browser, or use the **Live Server** extension in VS Code:

1. Install Live Server from the VS Code Extensions view if it is not already installed.
2. Open `index.html`.
3. Select **Go Live** in the status bar.

Live Server serves the static project locally and refreshes the browser when files change. There is no separate development server command or compilation step.

## How It Works

1. **Start a match:** The game initializes a new score and statistics, places the puck and mallets, and starts the animation loop with `requestAnimationFrame`.
2. **Move your mallet:** Mouse movement or touch input is converted to canvas coordinates. The player mallet is clamped to the left half of the table and kept within its rails.
3. **Play the puck:** Each active frame updates the puck and CPU positions. Puck velocity is reduced by friction; table-edge collisions reflect its direction, and mallet impacts apply a velocity-based collision response.
4. **CPU response:** The CPU moves on the right half of the table. When the puck approaches, it estimates an intercept using the puck's current motion; otherwise, it returns toward a home position or tracks the puck more loosely. Its reaction speed, occasional errors, and hit cooldown shape its behavior.
5. **Score and continue:** A puck passing through a goal opening awards a point. The game briefly displays the goal, updates streak and hit statistics, then resets the puck for another rally. Its launch direction alternates after a goal.
6. **Finish the match:** The first side to reach seven goals wins. A final screen shows the result and score; choose **PLAY AGAIN** or press **Space** to start a fresh match.

The total puck speed multiplier rises after each pair of goals, up to a maximum of 2×. When either side reaches six points, slow motion and a game-point treatment activate for the remainder of the match. The **S** key toggles the generated sound effects.

## Future Improvements

- Add selectable CPU difficulty levels and tune opponent behavior for each level.
- Add keyboard and gamepad controls as alternatives to pointer input.
- Save match statistics between sessions and provide a local match history.
- Add settings for sound volume and other gameplay preferences.
- Improve small-screen layout and provide additional accessibility options.

<div align="center">

## Author

**RAHUL DE**

Created with ❤️ by RAHUL DE

</div>
