# Stripomania Slider
A night scene is cut into strips, shuffled, and you slide the pieces back into place. Single self-contained `index.html`: no build, no network, no external requests.

Live: https://vvaynethomas.github.io/lb02-stripomania-slider/

## Play
- Three procedurally generated scenes, picked by seed: Lighthouse, Harbour of Lost Umbrellas, Observatory.
- Difficulty: 8, 16 or 24 pieces, cut vertically or horizontally.
- Drag a piece (mouse or touch; it lifts and the others slide aside), or use the keyboard: the arrows along the cut direction move the selected piece, the cross arrows choose a piece. On-screen buttons do the same for touch.
- Par is the minimum number of adjacent swaps for the shuffle, so a perfect run equals par. Stars: 3 within about 20% of par, 2 within 1.8x par + 4, otherwise 1.
- Undo (Z) reverts your last gesture. Peek (P, +3 penalty) flashes the finished picture. Hint (H, +5 penalty) puts one piece home. Guides (G) overlay piece numbers and cap you at 2 stars.
- Daily puzzle: seeded by your local date (scene chosen by the date). Winning it extends a streak kept in localStorage (`stripomania.v2`). The result panel gives a copyable share text.
- Quiet WebAudio snap and win chime, created only after a first gesture; muted by default, toggle with M. Honours prefers-reduced-motion.

## Run
Open `index.html` directly.
