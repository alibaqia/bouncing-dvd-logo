# Bouncing DVD Logo

A tiny, deterministic simulation of the classic bouncing DVD logo, plus a link to the full tool at [dvdscreensavers.com](https://dvdscreensavers.com/).

The full version runs full screen in the browser, lets you customise the logo, text or image, counts corner hits, and exports video, GIF and offline HTML files. There is also a [DVD screensaver GIF maker](https://dvdscreensavers.com/dvd-screensaver-gif/) with ready-made looping GIFs, including one that hits the corner on every loop.

## How the bouncing works

The simulation uses a fixed time step of 1/240 second. Every step, the logo moves by its velocity, then reflects off any wall it crossed: hitting the left or right wall flips the horizontal velocity, and hitting the top or bottom wall flips the vertical velocity. The position is mirrored back inside the bounds, so the logo never leaves the screen and never sticks to a wall. Each bounce also switches the logo to a new colour, never the same one twice in a row.

Because the step size is fixed and the starting state is seeded, the same run always produces the same path. Frame rate does not change the result: a slow frame simply runs more steps.

## Corner-hit detection

A corner hit is when both walls are reached within 1 pixel in the same step: the logo touches a vertical wall and a horizontal wall at the same time. That is the rare moment everyone waited for on a real DVD player. The full tool counts these hits and can flash the logo white on the exact frame.

```js
const STEP = 1 / 240;

function step(state, bounds) {
  state.x += state.vx * STEP;
  state.y += state.vy * STEP;

  const hitX = state.x <= 1 || state.x + state.w >= bounds.w - 1;
  const hitY = state.y <= 1 || state.y + state.h >= bounds.h - 1;

  if (state.x <= 0) { state.x = -state.x; state.vx = Math.abs(state.vx); }
  if (state.x + state.w >= bounds.w) {
    state.x = 2 * (bounds.w - state.w) - state.x;
    state.vx = -Math.abs(state.vx);
  }
  if (state.y <= 0) { state.y = -state.y; state.vy = Math.abs(state.vy); }
  if (state.y + state.h >= bounds.h) {
    state.y = 2 * (bounds.h - state.h) - state.y;
    state.vy = -Math.abs(state.vy);
  }

  return hitX && hitY; // true on a corner hit
}
```

## Demo

`index.html` in this repo is a standalone demo using the same reflection logic. No tracking, no dependencies. Open it in any browser, or see it live on GitHub Pages.

Full version: [dvdscreensavers.com](https://dvdscreensavers.com/)

## Licence

MIT. See [LICENSE](LICENSE). DVD and the DVD Video logo are trademarks of their respective owners. This project is not affiliated with or endorsed by them.
