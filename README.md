# YouAreAnIdiot — image-only test

The current test build is intentionally minimal:

- The main page shows only the temporary test face on a black background.
- Clicking the face requests up to four real browser pop-up windows.
- Each pop-up contains only the same face image, with no imitation Windows XP title bar, buttons, captions, or in-page controls.
- Pop-up windows attempt to move around using `window.moveTo()`.
- Closing the main tab asks the pop-up windows to close too.

Browsers may block some pop-ups or ignore scripted window movement. Allow pop-ups for this site to test the windows. The browser's own outer window frame cannot be removed by a webpage; only the content inside each window is image-only.

The image is temporary test artwork. It will be replaced when the final PNG is supplied.
