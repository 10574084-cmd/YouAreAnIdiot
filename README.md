# YouAreAnIdiot — expanding pop-up test

- The main page shows only the temporary test face.
- Clicking it opens the first real browser pop-up.
- Clicking the face inside a pop-up opens one more pop-up.
- The chain is bounded at 12 windows. When the limit is reached, every open window stops moving and changes to a black, full-window ending with the message and test face.
- A 25-second session timer also ends the moving phase if the limit has not been reached.
- Closing the main tab sends a close signal to the pop-ups it started.

The image-only pop-ups use best-effort `window.moveTo()`. Browsers may block pop-ups or ignore scripted window movement. "Full-screen" here means the page content fills each pop-up's viewport; websites cannot force every separate browser window into operating-system fullscreen at once.

The smiley is temporary test artwork.
