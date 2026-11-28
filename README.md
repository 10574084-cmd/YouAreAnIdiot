# YouAreAnIdiot — Lost Signal

A browser-only analog-horror homage inspired by early-2000s pop-up pages.

## Current build

- Retro draggable windows are simulated **inside the page**, not opened as operating-system pop-ups.
- The demo is bounded to eight windows and stops them together before the story text appears.
- The sequence asks: **“WHY ARE YOU STILL HERE?”** followed by: “You know I'm a 2003 malware program. So tell me... why are you still here?”
- A face-art slot fades in, then the experience moves to `final.html`.
- The **END DEMO** button immediately stops all timers and simulated windows.

## Add your own media

Place your own artwork and licensed audio in these paths:

- `assets/face.png` — PNG used during the fade-in and on the final page.
- `assets/slow-theme.mp3` — audio used on the final page. The player starts only after the visitor presses its button and plays at 0.72× speed.

The pages work without those files; a placeholder is shown until they are added.

## Run locally

Open `index.html` in a browser, or publish the repository with GitHub Pages.

This project is a controlled visual simulation. It does not create real browser pop-ups, persist in the background, or interfere with the visitor's device.
