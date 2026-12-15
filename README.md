# Strand Visualizer

An interactive page showing how a moored strand of small CTD sensors would sample a **simulated** ocean and how well it would rebuild the sound-speed profile and its sound duct.

**Open it:** https://kevinstanzione.github.io/Strand-Visualizer/

## What it shows

- **Five locations:** Nansen Basin (north of Svalbard), Fram Strait (west of Svalbard), Lofoten Basin (Norwegian Sea), Beaufort Slope, and off San Diego (the SOFAR channel).
- **Seasons:** up to four per location, where the data allow. The ocean is today's: World Ocean Atlas 2015–22 averages where available, the Nansen Legacy casts (2018–21) in the Nansen Basin, and the 1991–2020 averages at the Beaufort Slope.
- **The water column:** depth views down to the seafloor, plus the true sound-speed profile next to the one the strand rebuilds.

## What it is not

Everything on the page is simulated. Backgrounds come from the World Ocean Atlas 2023 (NOAA NCEI), with added variability: internal waves, eddies and water-mass swings. The page explains where that variability comes from at each location. Nothing here is live data or measured by real hardware. The locations are illustrations, not deployment sites.

## Running it locally

The page is plain HTML and loads its JSON run files with relative paths, so any static web server works:

```
python -m http.server
```

Then open http://localhost:8000.
