# YouAreAnIdiot — Lost Signal

A browser-only analog-horror homage inspired by the early-2000s pop-up page.

## Current test build

- The provided test smiley is embedded in the page and is the start button: click the face.
- Retro draggable windows move around inside the page.
- Closing a simulated window creates up to two replacements, with a hard cap of 10 total windows.
- After 12.5 seconds, every simulated window stops together and the black-screen story begins.
- The story line is: “You already know I'm a 2003 malware program. So tell me... why are you still here?”
- The test face fades in, then the page moves to `final.html`.
- **END DEMO** immediately stops the simulation.

The demo does not open real browser/system pop-ups, persist after the tab closes, or interfere with the visitor's device. All effects remain inside the current page.

## Later media replacements

The current smiley is temporary test artwork. Replace the embedded image data in `index.html` and `final.html` when the final PNG is supplied.

Add your own licensed audio file at `assets/slow-theme.mp3` for the final page's user-started, slowed audio player (0.72×).

## Publish

The Pages workflow in `.github/workflows/pages.yml` deploys the `main` branch to GitHub Pages.
