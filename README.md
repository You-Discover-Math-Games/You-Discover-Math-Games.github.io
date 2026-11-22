# You Discover Math Games

Two browser-based math games for middle school students. Each one is a single static HTML page with no build step or backend.

## Games

### Euclid Says — [play](https://you-discover-math-games.github.io/EuclidSays/)

A geometry construction game built on an embedded [GeoGebra](https://www.geogebra.org/) canvas. Each round gives a prompt such as:

> If possible draw a (plane) geometric figure and label two angles A and B, one of which is acute and the other of which is obtuse, such that angle A and angle B are supplementary.

Players draw and label the figure, or mark the prompt **Impossible**, then write their reasoning. They can save the drawing, the prompt, and their explanation as a PNG to check later.

- **Easy / Medium / Hard** add one, two, or three conditions (angle type, angle relationship, and a third angle C).
- Every prompt has a numeric **Problem ID**, so a teacher can assign the same problem to a whole class.
- Settings let you turn individual terms on or off (acute, obtuse, right, congruent, complementary, supplementary, adjacent).
- A built-in tutorial covers the GeoGebra tools the game needs, with GIFs.

### Race to Hilbert's Hotel — [play](https://you-discover-math-games.github.io/Race2HH/)

A two-player board game for practicing one-step linear equations. Players take turns rolling for an equation (`x + a = b`, `a - x = b`, …), and a correct answer moves their piece forward by the answer's value. Some board squares send you forward or back, give an extra turn, or take you across a bridge shortcut. The first player to reach Hilbert's Hotel wins.

Settings control:

- which equation forms appear
- the range for `a` and `b`
- whether answers must be positive whole numbers or can be any integer
- the wrong-answer rule: none, move back one space (**Penalty**), or the other player gets to answer (**Steal**)

## Running locally

Open `EuclidSays/index.html` or `Race2HH/index.html` in a browser. Euclid Says needs an internet connection to load GeoGebra.

## Repository layout

```
EuclidSays/   index.html, tutorial GIFs, favicon
Race2HH/      index.html, board and piece images
              (path/bridge SVG + PNG and hilbert.gif are source art and aren't loaded by the page)
```
