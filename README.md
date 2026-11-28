# butterfly

<p align="center">
  <img src="assets/demo.gif" alt="butterfly made of 0s and 1s" width="720">
</p>

3d butterflies drawn with ascii characters, in the browser. no install, no libraries, just open `index.html`.

drag to rotate, scroll to zoom, click anywhere to add more butterflies.

there are 6 kinds: monarch, morpho, luna, swallowtail, glasswing and aurora (that one's made up). the morpho changes color when you rotate around it, like the real one does.

```
1-7     switch butterfly
space   pause
c       color on/off
f       they follow your mouse
g       switch characters (classic, dense, binary, blocks)
```

## how it works

each butterfly is a few thousand 3d points. every frame they get rotated, projected onto a grid of characters, and the brightness of each point picks which character gets drawn, from ` .:-=+*#%@`. the wings flap by rotating each half around the body, and the back wings run a little behind the front ones.

MIT license
