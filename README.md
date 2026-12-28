# Tile Layout Planner

Tile Layout Planner was create to explore how the starting point of a flooring pattern affects the number of tiles you need. You can draw a room, try different layouts and estimate the cost of materials before you buy them.

[**Open Tile Layout Planner**](https://eliza-wollinger.github.io/tile-layout-planner/)

[![An L-shaped room with a herringbone pattern. Moving the pattern reduces the order from ten boxes to nine.](assets/gifs/tile-layout-planner.gif)](https://eliza-wollinger.github.io/tile-layout-planner/)

## How one room went from ten boxes to nine

In the demo, I used an L-shaped room with a floor area of 14.52 m². I chose 600 × 1,200 mm tiles, a 3 mm joint and a herringbone pattern at 45°.

I kept the angle fixed and let the planner test 133 positions. The room and the tiles stayed the same. Only the starting point changed.

| Measure | Starting layout | Best layout found |
| --- | ---: | ---: |
| Whole tiles | 8 | 9 |
| Tiles that need cutting | 28 | 21 |
| Total tiles before reserve | 36 | 30 |
| Area left over after cutting | 11.515 m² | 7.190 m² |
| Tiles with a 10% reserve | 40 | 33 |
| Boxes of 4 tiles | 10 | 9 |
| Estimated cost at R$120 per box | R$1,200 | R$1,080 |

The new layout needed **six fewer tiles**. With a 10% reserve, the order came to 33 tiles. Since the shop sells them in boxes of four, I would need nine boxes, or 36 tiles in total.

At the example price, that saves **R$120**.

## Try it yourself

1. Open the [planner](https://eliza-wollinger.github.io/tile-layout-planner/planner.html) and choose a room shape. Enter the dimensions in millimetres.
2. Select **Choose pattern** and pick a layout. Set the tile size and the gap between tiles.
3. Select **Move layout** and drag the pattern. Watch the tiles along the walls. Diagonal lines mark the tiles that need cutting.
4. Select **Optimize layout** and then **Find best fit**. Compare the two drawings and the tile counts.
5. Choose **Apply best found** or **Keep current**. Enter your reserve, the number of tiles per box and the price per box.

For a quick test, download [optimization-demo.json](examples/optimization-demo.json) and load it with **Open project**. This example uses a simple grid so you can see how the starting point affects the cuts.

## What you can do

- **Draw a floor plan.** Choose a rectangle, an L, U or T shape, or a trapezoid. For a custom room, draw the corners and adjust their coordinates.
- **Work around obstacles.** Add rectangular pillars or mark areas that do not need flooring.
- **Combine materials.** Split a room into two areas and set a different material or pattern for each one.
- **Compare patterns.** Try an aligned grid, running bond, herringbone, basket weave or regular hexagons. You can also use rectangular wood planks.
- **Save your work.** The planner saves changes in your browser. Use **Save JSON** to keep a copy you can edit later, or **Export SVG** to share the drawing.

## How the planner checks whether a tile fits

A tile can sit inside the room, cross a wall or fall outside the floor plan. To tell these cases apart, the planner calculates how much of each tile lies inside the area you want to cover.

### Ear clipping triangulation

An L-shaped room has an inward corner. In geometry, this makes it a *concave polygon*.

The planner uses **ear clipping** to divide the room into triangles. It removes one triangle at a time until only the last triangle remains. It then removes the space taken up by pillars.

This leaves smaller regions with no inward corners. These are called *convex regions*.

### Sutherland–Hodgman polygon clipping

The planner uses the **Sutherland–Hodgman algorithm** to find the part of a tile that lies inside each convex region.

Imagine a tile that crosses a wall. The algorithm checks the tile against one boundary at a time. It keeps the corners on the inside and adds a point wherever a tile edge crosses the boundary. The shape that remains shows how much of the tile fits.

A single tile can overlap several triangles. The planner adds up the areas of all the parts that belong to that tile before it counts the piece.

| Area inside the floor plan | How the planner counts the tile |
| --- | --- |
| None | Ignore it |
| The full tile area, within a small rounding tolerance | Count one whole tile |
| Part of the tile area | Count one tile that needs cutting |

This matters because the lines between triangles are part of the calculation. A tile that crosses one of those lines may still fit without a cut.

See [room-geometry.js](room-geometry.js) for the clipping algorithm and [geometry.js](geometry.js) for the tile counts.

## How the planner finds a better layout

Clipping tells the planner which tiles fit in one layout. To compare layouts, the planner uses a **heuristic search**. It tests a set of starting points and takes a closer look at the most promising ones.

For each angle, the search starts with an 8 × 8 grid. It then runs three more rounds, each time testing a smaller 5 × 5 grid around the best position found so far. It skips positions it has already tested.

The planner ranks layouts in this order:

1. Use fewer tiles.
2. If two layouts need the same number of tiles, choose the one with fewer tiles to cut.
3. If both counts are equal, choose the layout with less material left over after cutting.

By default, the planner keeps your angle. You can also ask it to test 0°, 45° and 90°.

The search includes your current layout. **Best found** means the best result among the positions tested. Another position may give a better result.

The search runs in a [optimizer-worker.js](optimizer-worker.js) so the editor stays responsive. The search and ranking rules are in [optimizer.js](optimizer.js).

## How the purchase estimate works

The planner adds the reserve before it rounds up to full boxes. In the formulas below, `ceil` means rounding up to the nearest whole number.

```text
tiles = whole tiles + tiles that need cutting
tiles with reserve = ceil(tiles × (1 + reserve percentage / 100))
boxes = ceil(tiles with reserve / tiles per box)
cost = boxes × price per box
```

The bottom panel shows totals for the current room. The purchase estimate applies to the selected area. If two rooms use the same product, the planner calculates their orders separately.

### What the estimate leaves out

The planner assumes that each tile that needs cutting comes from a new piece. If you can reuse leftover pieces, you may need fewer tiles.

The estimate also leaves out material lost to the saw blade, broken tiles, gaps around walls and limits on how narrow a cut can be. Check your measurements and the installation instructions before placing an order.

## Run locally

The app uses JavaScript, SVG and CSS. It runs in the browser without a backend or external libraries.

To run the local server, use Node.js 20 or later.

```bash
git clone https://github.com/eliza-wollinger/tile-layout-planner.git
cd tile-layout-planner
npm run dev
```

Open [http://127.0.0.1:3000](http://127.0.0.1:3000).

To run the tests:

```bash
npm test
```

The [test suite](tests/) covers room shapes, pattern geometry, tile counts, layout optimization and saved projects.

## Project files

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Home page with an interactive pattern comparison |
| [planner.html](planner.html) | Room editor and layout controls |
| [style.css](style.css) | Page layout and visual styles |
| [app.js](app.js) | User actions, undo and redo, local storage and SVG drawing |
| [room-geometry.js](room-geometry.js) | Room outlines, triangulation, pillars and polygon clipping |
| [geometry.js](geometry.js) | Pattern generation, tile counts and purchase estimates |
| [optimizer.js](optimizer.js) | Search for better starting positions |
| [optimizer-worker.js](optimizer-worker.js) | Background processing for the search |
| [project.js](project.js) | Checks saved projects and loads older formats |
| [server.mjs](server.mjs) | Local development server |

## More examples

Download a JSON file and select **Open project** in the editor.

- [L-shaped room with a pillar](examples/l-room-with-pillar.json) — see how an obstacle affects two flooring areas.
- [Pattern library](examples/pattern-library.json) — explore the available patterns in separate rooms.
- [Bathroom](examples/bathroom.json) — try two materials in one room.

## Ideas for future versions

- Reuse leftover pieces across the layout.
- Combine orders for rooms that use the same product.
- Export a PDF with the floor plan and shopping list.
- Import a floor plan from an image or a DXF file.

## Feedback

If you find a layout that gives an unexpected result, please [open an issue](https://github.com/eliza-wollinger/tile-layout-planner/issues). Include the room dimensions, tile size and pattern so I can reproduce it.