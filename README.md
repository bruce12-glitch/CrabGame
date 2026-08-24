# Crab Wars

A small, single-page 3D beach brawler built with vanilla JavaScript and Three.js. Fight through increasingly difficult waves of crabs, keep your combo alive, and beat your local high score.

## Play

Open `index.html` in a modern browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

The game loads Three.js and fonts from CDNs, so an internet connection is needed on first load unless those assets are cached.

## Controls

- **Desktop:** `WASD` or arrow keys to move, `J` or `Space` to slash, `K` to fire bubble shots, `Shift` to dash, `P` or `Esc` to pause, `M` to mute.
- **Touch:** drag on the left side for the joystick; use the coral button to slash and the teal button to fire bubbles.
- The bubble attack automatically aims at the nearest enemy in front of the player.

## Gameplay

- Survive waves of **grunts**, ranged **spitters**, and tough **brutes**.
- Slashes deal close-range damage and bubble shots provide safer ranged damage.
- The player crab has faster, more responsive movement. Shift dash gives a short burst of movement and brief invulnerability, with a cooldown.
- The player is stronger: slashes deal 4 damage and bubble shots deal 3 damage.
- Consecutive defeats build a score multiplier. The chain expires after a short timeout.
- Waves award a score bonus and a small heal. Pink star pickups restore health.
- Your best score is stored locally in the browser.

## Features

- Responsive desktop and mobile layout with safe-area support.
- 3D low-poly beach arena, animated palms, clouds, water, campfires, crabs, particles, floating combat text, hit-stop, screen shake, and damage vignette effects.
- Lightweight synthesized sound effects using the Web Audio API, with mute support.
- No build step, framework, or backend required.

## Development notes

The project intentionally consists of one self-contained `index.html` so it can be shared or hosted as a static page. Keep external asset usage lightweight and test both portrait touch layouts and desktop keyboard input when changing gameplay or HUD code.
