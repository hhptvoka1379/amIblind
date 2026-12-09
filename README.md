# amIblind

A colour vision screening test in the style of dot-plate (Ishihara-type) tests, shown one plate per screen.

Live: https://hhptvoka1379.github.io/amIblind/

- 15 plates generated in the browser: 2 controls, 8 red-green plates at falling contrast, 2 split plates that tell protan from deutan, 2 blue-yellow plates, and 1 blank plate.
- Each figure differs from its background in one cone type only (LMS cone space; Viénot, Brettel & Mollon 1999 for protan/deutan and Brettel 1997 for tritan), with ±25% random brightness per dot so only colour gives it away.
- Numbers change on every run.

This is a screening on an uncalibrated screen, not a diagnosis. An optometrist can confirm a result with printed plates under standard light, or an anomaloscope.

Single file, no build step: open `index.html`.
