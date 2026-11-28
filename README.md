# YouAreAnIdiot — Lost Signal

A browser-only homage to the early-2000s pop-up experience, using the real-window technique from the opt-in `OdioElTrojano.org` project.

## Real window test

- Clicking the test face opens one real browser pop-up using `window.open()`.
- Each additional real pop-up requires a separate click on **OPEN ANOTHER POP-UP** (on the main page) or **OPEN ANOTHER WINDOW** (inside a pop-up).
- The session is capped at four real windows. Closing one does not spawn replacements.
- Pop-up windows attempt to move around the screen with `window.moveTo()`, using the same best-effort animation approach as `OdioElTrojano.org/player.html`.
- After 18 seconds, the main page broadcasts a freeze signal. All pop-up windows stop moving and show the same story text and test face.
- **END DEMO** sends a close signal to the pop-ups. Closing or navigating away from the main page also asks the pop-ups to close.

## Browser limits

The browser may block pop-ups until allowed for this site. Some browsers and operating systems ignore scripted window movement; in that case, the windows still open separately and can be moved manually. The experience does not keep opening windows after a close, run after the page is closed, or prevent the user from closing windows.

## Test artwork and final media

The current smiley is temporary test artwork. Replace the embedded image data in `index.html` and `popup.html` when the final PNG is ready. The separate `final.html` page remains the slot for the later ending and licensed slow audio.
