# Public page for quipriot.app

A plain web page with no build step: publish this folder as it is. It is separate from the game,
which lives at play.quipriot.app, so changing one never touches the other.

- Every button goes to the game through `https://play.quipriot.app/...` links in `index.html`.
  To point them somewhere else, replace that address throughout the file.
- The room code box opens `/join?code=ABCD` on the game.
- Pictures in `img/tv-*.webp` are screens from the game. Refresh them when the game's look changes.
- Player counts, titles and prompts come from the game's own code. Update them here if they change there.

## When the Fire TV app is in the Amazon store

Amazon only allows its badge while the app is available in its store, so the page says "coming soon" until then.

1. In `index.html`, replace `ASIN` in the badge link with the app's ASIN from its store page, and open the link to check it.
2. Change `<body data-store="soon">` to `data-store="live"`. That swaps in the badge, the first how-to step and the answer under Questions.
3. If the app ever leaves the store, change it back to `soon` straight away.

`img/amazon-appstore-badge.png` is the white English badge from Amazon and must stay unchanged: no recoloring, cropping, stretching or added
effects. Rules and files: https://developer.amazon.com/support/legal/tuabg
