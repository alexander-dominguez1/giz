# Swarf feeds and speeds

A CNC feeds and speeds calculator for milling, drilling and turning, in inch or metric. The whole app is one file, `index.html`, with no build step and no dependencies apart from two Google Fonts.

## Open it

Download or clone the repository and double-click `index.html`. It opens in any modern browser and works offline, except that the fonts fall back to system fonts.

## Edit it

Open `index.html` in any text editor (VS Code is a good free choice). Save your changes and refresh the browser to see them.

Where things live in the file:

- **Cutting data:** the `M` array near the top of the `<script>`. Each row is: group, name, material class, carbide SFM, HSS SFM, chip load as a fraction of diameter, unit power (hp per in³/min), turning SFM, and drill feed per rev as a fraction of diameter.
- **Coatings:** the `CO` array (name, speed factor for ferrous metals, speed factor for nonferrous).
- **Machine presets:** the `PRE` object (name, max rpm, min rpm, hp, max feed in in/min), with one list for mills and one for lathes.
- **Calculations:** the `calc()` function, with one branch each for milling, drilling and turning.
- **Diagram:** the `draw()` function.
- **Look:** the `<style>` block at the top. The colors are CSS variables in `:root`.

All of the math works internally in inches and is converted for display, so new cutting data goes in inch units.

## Working together

1. Pull the latest version before you start (`git pull`).
2. Make your change and check it in the browser.
3. Commit with a short message that says what changed, then push.

The cutting data are rounded starting values from typical tool catalog and handbook ranges. Your tool maker's chart for the exact tool should win.
