# Human Variation Atlas

A [visualisation](https://xuanx1.github.io/ge-nome/) of the **1000 Genomes Project** reference cohort — an animated DNA double helix that unwinds into the raw A·T·C·G sequence, surrounded by notes that draw out what the data revealed.

Every figure is sourced from the project's own publications (1000 Genomes Project Consortium, *Nature* 2015; Byrska-Bishop et al., *Cell* 2022).


## Features

A single editorial page (`index.html`, no build step) in five numbered chapters, each ending in a plain-language **takeaway**:

- **Hero helix**: the animated canvas double helix (Artistic / Scientific morph). Hover to slow it and read any base pair and its rarity tier; a live counter steps through the 2,504 genomes.
- **01 Scale**: a 3,200-book "library" (one book = 1M letters). Pick a layer, from 4–5M variant sites down to the ~27 rare-disease variants, to see how many books it touches.
- **02 Rarity**: a 100-square waffle that flips between *the catalogue* (76% rare) and *one person* (1–4% rare).
- **03 People**: all 2,504 genomes as dots by population, plus the regions that were never sampled, and variant sites per genome by ancestry.
- **04 Depth**: a read-pileup simulator. Drag coverage from 1× to 40× (presets 7.4× and 30×) and watch a heterozygous call go from missed to confident.
- **05 Gene lab**: eight famous variants (LCT, HERC2, SLC24A5, EDAR, ALDH2, ABCC11, APOE, HBB) with chromosome map and per-ancestry frequency grids. Choose a lens, style, name and note, then:
  - **Save specimen**: stored in `localStorage` and shown on the "My specimens" shelf,
  - **PNG**: downloads a 1080×1350 specimen card,
  - **Link**: copies a URL (`#g=LCT&l=EUR&s=sci&n=…`) that reopens the exact settings.

## Fonts

- **Space Grotesk** — headings & body
- **IBM Plex Mono** — labels, legends
- **Montserrat** — the base-pair counter


## Data

- 2,504 unrelated individuals across **26 populations** / 5 ancestry groups (phase 3); expanded to **3,202** with 698 relatives completing 602 trios at 30× (GRCh38).
- ~88M variants catalogued; ~64M are rare (<0.5%), ~12M low-frequency (0.5–5%), ~8M common (>5%).
- The 26 populations are **not** all of humanity — Middle Eastern, much of Southeast Asian, Slavic, Indigenous American, Ainu and Oceanian peoples are unsampled.
