# Dice Logo Studio

A logo generator that runs on accidents. It throws a few shapes onto a canvas at random, combines them in one of 26 ways, and shows nine results at a time so you can pick the one that happens to look like a logo.

![Main screen with nine candidates](docs/screenshot.png)

Try it at https://nohseongmin.github.io/dice-logo-studio/

To run it locally, open `index.html` in a browser. There is nothing to install or build. The interface is in Korean, and the page loads Tailwind CSS and web fonts from a CDN, so it needs an internet connection to look right.

## How it works

1. Each logo rolls two to four dice. A die decides the size of one shape.
2. Shapes come from a set of eight: circle, half circle, quarter circle, triangle, square, pill, drop, and cross. One logo uses one or two kinds.
3. Half of the logos are placed freely. The other half snap to a grid and turn in 90 degree steps, so straight edges line up and the result looks more geometric.
4. A mode combines the shapes. The nine candidates always use nine different modes.
5. A cleanup pass scales the logo to a common size, centers it, removes specks and pinholes, and softens sharp corners. Modes built on thin lines or dots are only scaled and centered.

## Modes

![One example of each of the 26 modes](docs/modes.png)

## Controls

| Korean label | What it does |
|---|---|
| 주사위 다시 굴리기 | Rolls nine new logos |
| 색상 변경 | Changes the color of all nine and keeps their shapes |
| 배경없는 PNG 다운로드 | Saves the selected logo as a 600 x 600 transparent PNG |
| SVG 다운로드 | Saves the selected logo as a vector file |
| 이전 9개, 다음 9개 | Moves through earlier rolls |

Earlier rolls are kept until the page is reloaded.

## SVG export

Several modes work on pixels, so the SVG is traced from the finished image. Marching squares finds the outline between pixels, and Schneider's curve fitting turns it into lines and Bézier curves.

![The same corner as PNG and as SVG](docs/svg-zoom.png)

Fine patterns such as Field, Ripples, and Moiré lose a little detail along their edges. Solid shapes come out nearly identical to the PNG.

## Implementation

Vanilla JavaScript and Canvas 2D in a single file, `index.html`. To add a mode, add an entry to `INTERACTION_MODES`, write a render function, and connect it in `drawMode`.
