# Perfboard Planner

Plan a soldered perfboard build before you cut or solder anything.
Perfboard Planner is a single-page web app that lays out modules on a 2.54 mm
hole grid, checks that everything fits, tells you which commercial board to buy
and where to cut it, and prints a 1:1 template you can hold against your enclosure.

It runs entirely in your browser: no install, no account, no server and no network
requests.

**Live demo:** https://joeldin.github.io/perfboard-planner/

![Layout view with the example ESP32-DIV design](docs/layout.png)

## What you can use it for

- **Checking that a project fits an enclosure.** Board outlines are shown in real
  millimetres, including the edge margin, so you can compare them with the inside of
  a 3D-printed or off-the-shelf case before you buy anything.
- **Moving a breadboard prototype onto perfboard.** Place the dev board and modules,
  draw the point-to-point wires on the top or bottom side, and get a wire list that
  says which pin goes where.
- **Buying the right board and cutting it once.** The cutting plan picks the smallest
  board in your catalogue that fits and tells you which hole row to score.
- **Stacking boards.** Put a display on a second board above the main one and check
  in the side view that the tallest part does not hit it.
- **Documenting a build.** Export a PDF with the bill of materials, cutting plans,
  both sides of every board (bottom side mirrored, as you see it while soldering),
  1:1 templates and the wiring tables, to keep next to the soldering iron or to share.
- **Teaching and workshops.** Students can plan a layout and check it for overlaps
  without wasting boards.

It ships with presets for an **ESP32-S3 handheld radio tool** in the style of the
open-source [ESP32-DIV](https://github.com/cifertech/ESP32-DIV) (CC1101, NRF24L01,
PN532, IR, GPS, 2.8" ILI9341 touch display), but every board and part can be used for
any perfboard project.

## Features

- **Layout editor**: drag, rotate (R) and delete parts; snap to the 2.54 mm grid;
  zoom and pan; undo/redo.
- **Two-sided boards**: single-sided (FR2) or double-sided (FR4) boards, parts and wires
  on the TOP or BOTTOM side.
- **Real sizes**: each part has an editable body size in mm, so a module you measured
  with a ruler is drawn and collision-checked at its real size.
- **Live checks**: parts hanging off the board, two pins in one hole, overlapping parts
  on the same side, and how many holes are used.
- **Cutting plan**: recommends a commercial board from an editable catalogue
  (2×8 cm up to 10×22 cm) and gives step-by-step cutting instructions with a diagram.

  ![Cutting plan view](docs/cutting-plan.png)
- **Display mounting and side view**: standoff height, board thicknesses, display-to-ESP32
  wiring table and a to-scale cross-section of the stack.
- **Exports**: JSON (to save and reload a design), PNG (current view) and a multi-page
  PDF with 1:1 printable templates and a 50 mm scale bar.

## Quick start

Use the [live demo](https://joeldin.github.io/perfboard-planner/), or run it locally:

```sh
git clone https://github.com/JoelDin/perfboard-planner.git
cd perfboard-planner
# open index.html in any modern browser, e.g.
xdg-open index.html      # Linux
open index.html          # macOS
start index.html         # Windows
```

There is nothing to build. Keep the `vendor/` folder next to `index.html`: the PDF
export loads jsPDF from it.

## How to plan a build

1. **Measure the space inside your enclosure** (not the outside, and leave room for screws).
2. **Set the board size in holes.** Select the board and enter columns and rows. The panel
   shows the resulting outline in mm. To go the other way:

   `holes = (inside size in mm − 2 × edge margin) / 2.54 + 1`, rounded down.

   For example, a 50 mm wide space with a 1.5 mm margin gives 19 columns (48.7 mm outline).
3. **Add parts** from the library on the left, or click **Load ESP32-DIV design** to start
   from the example. Measure your real modules and type their size into the component
   panel: preset sizes are typical values, not your exact part.
4. **Fix every warning** in the *Checks* panel and draw the wires (W).
5. **Open *Cutting plan***, count the holes on the boards you actually bought and
   correct the catalogue, then follow the instructions.
6. **Export the PDF**, print the 1:1 pages at 100 % (no "fit to page"), check the 50 mm
   scale bar with a ruler and hold the template against your enclosure.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `V` | Select tool |
| `W` | Wire tool (click holes, double-click or `Enter` to finish, `Esc` to cancel) |
| `R` | Rotate the selected part 90° |
| `Del` / `Backspace` | Delete the selected part or wire |
| `Ctrl+Z` / `Ctrl+Y` (`Ctrl+Shift+Z`) | Undo / redo |
| Mouse wheel | Zoom |
| `Space` + drag, or middle mouse button | Pan |

## Accuracy notes

- Part sizes are typical values from datasheets and sellers, for example 86 × 50 mm for
  the 2.8" ILI9341 module, 41 × 15 mm for the NRF24L01+PA+LNA and about 62.7 mm for the
  ESP32-S3-DevKitC-1. Clones differ, so **measure your parts**.
- Only the 2×4 header of the CC1101 module is modelled, because board sizes vary a lot
  between sellers: enter your module's size in the component panel.
- Pin labels show the GPIO used by the example design. **Check every pinout against the
  silkscreen of your own module** before soldering.
- Hole counts in the board catalogue are approximate and vary by manufacturer: count
  the holes on your real board.

## Privacy

- The page makes **no network requests**: no CDN, no fonts, no analytics, no cookies.
- Your design is stored only in your browser's `localStorage` and in the files you
  choose to export. Clearing the site data removes it.
- Loaded JSON files are validated and every piece of text is escaped before it is shown,
  so opening a design someone sent you cannot run code in the page.
- Exported PDFs contain only the project name, the export date (no time of day or time
  zone) and your design: no author or device information.

## Project structure

```
index.html          the whole app: HTML, CSS and vanilla JavaScript (SVG rendering)
vendor/             jsPDF 4.2.1 (MIT), loaded only when you export a PDF
docs/               screenshots used in this README
```

## License

[MIT](LICENSE). jsPDF is distributed under its own MIT license, see
[`vendor/LICENSE-jspdf`](vendor/LICENSE-jspdf).

ESP32-DIV is an independent open-source project by CiferTech. This planner is not
affiliated with it; it only reuses its public pin assignment as an example.
