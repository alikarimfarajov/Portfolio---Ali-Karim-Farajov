# Ali Karim Farajov: Personal Portfolio

My personal website. I'm a first-year Computer Science student at ADA University, focused on embedded systems and data science.

**Live site: <https://alikarimfarajov.github.io/Portfolio---Ali-Karim-Farajov/>**

## What's on the site

- **Home:** a short introduction and my two favourite projects
- **About:** my background, skills, how I work, experience and gaming
- **Projects:**
  - Pipeline Progress & Control Deck: a desk gadget that shows how far a script has got
  - Smart Pull-up Bar: counts reps and stores records, built with an ESP32
  - Logic Gates, Hour of Code and Robotics, each with a video
- **Resume:** a one-page resume you can print or save as a PDF
- **Play:** a small browser game about my hobbies

## The game

Walk around a plaza and enter five places. Each one has a mini-game and a badge to earn:

| Place | Mini-game | Goal |
| --- | --- | --- |
| Stadium | AI Penalty Shootout | Score 3 of 5 against a keeper that remembers your shots |
| Kitchen | Grill Master | Plate all six steaks without burning or rushing any |
| Dev Lab | Bug Fix Sprint | Fix three code bugs, with 12 seconds for each |
| Airport | Skyline and Landmark Rush | Jump the luggage carts and reach the gate |
| Retro Arcade | Neon Reflex | Clear every block |

**Controls:** move with WASD, the arrow keys or by tapping. Press Space or tap to act. The game works on phones too.

The "Portfolio Scout AI" that sums up your run is simulated: it follows simple rules in the browser and doesn't call an AI service.

## Built with

- HTML, CSS and plain JavaScript, with no frameworks, libraries or build step
- HTML5 canvas for the game graphics and the Web Audio API for its sounds
- [Sora](https://fonts.google.com/specimen/Sora) and [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) from Google Fonts
- GitHub Pages for hosting

The site is responsive and respects reduced-motion settings. Apart from the game, its content is readable without JavaScript.

## Run it locally

Open `index.html` in a browser, or start a local server in this folder:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Project structure

```text
.
├── index.html          # Home
├── about.html          # About
├── projects.html       # Projects
├── resume.html         # Resume
├── play.html           # Game page
├── css/
│   ├── style.css       # Theme, layout, responsive and print styles
│   └── game.css        # Game styles
├── js/
│   ├── main.js         # Mobile menu, footer year, printing, scroll animations
│   └── game/
│       ├── core.js     # Shared helpers: drawing, particles, sound
│       ├── scout.js    # Rules for the simulated scout
│       ├── hub.js      # The plaza
│       ├── stadium.js, kitchen.js, devlab.js, airport.js, arcade.js
│       └── engine.js   # Main loop, input, score bar and pop-ups
└── assets/images/      # Photos, project artwork and favicon
```

The header and footer are repeated in all five HTML files, so a change to either needs to be made in each one.

## Contact

[karimfarajov@gmail.com](mailto:karimfarajov@gmail.com) · [github.com/restdev](https://github.com/restdev)
