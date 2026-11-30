# wave-function-collapse

An interactive visualization of the [wave function collapse](https://github.com/mxgmn/WaveFunctionCollapse) algorithm, built with React and TypeScript.

The grid starts with every cell undecided. Clicking a cell collapses it to a random pipe tile that is consistent with its neighbors. As neighboring cells collapse, each remaining cell narrows its set of valid tiles (its *entropy*), and the cell shades darker as fewer options remain.

## How it works

- Each tile is defined by which of its four edges are connected: up, left, right, and down. The set includes stubs, corners, straights, T-junctions, a cross, and blanks.
- For each uncollapsed cell, the valid options start as the full tile set. They are then intersected, side by side, with the tiles compatible with each collapsed neighbor: if a neighbor connects toward this cell, the cell must connect back, and if it doesn't, the cell must not.
- Each uncollapsed cell shows its remaining option count. Its opacity scales with how constrained it is.
- **Reset** generates a fresh grid.

## Tech

- React 18
- TypeScript
- CSS Modules
- Create React App

## Running locally

```sh
npm install
npm start
```

Then open http://localhost:3000.

## Roadmap

- Auto-complete: repeatedly collapse the lowest-entropy cell until the grid is filled (the button is stubbed but not implemented yet)
- Propagate constraints beyond direct neighbors, and handle contradictions
- Configurable grid size and tile sets
