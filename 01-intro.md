---
title: Intro
---

# Intro

## What is TreeMap (TM)?

TreeMap is a **tree-level model of the forests of the conterminous United States (CONUS)**. For every forested 30 × 30 m pixel, TreeMap identifies the single most similar Forest Inventory and Analysis (FIA) plot and assigns that plot's identifier to the pixel. Each FIA plot carries a measured list of trees: species, diameter, height, crown ratio, live/dead status, and more. So every forested pixel in TreeMap is backed by a real, field-measured tree list.

TreeMap builds on two national forest datasets that complement each other:

- **FIA** measures trees in great detail, but only on sample plots, about one plot per 6,000 acres. Its estimates are precise for states and the nation but get wide for small areas.
- **LANDFIRE** maps every 30 m pixel, but only with general classes such as cover, height, and vegetation type. It has no tree lists.

TreeMap combines them:

| Input | Role in TreeMap |
|---|---|
| **FIA plot data** (single-condition, forested plots) | The *reference* library of field-measured plots and trees that get imputed to pixels |
| **LANDFIRE** rasters (forest cover, height, vegetation type group, disturbance, topography) | The *target* data describing every pixel, and the forest mask (≥ 10% live forest cover) |
| **Daymet** climate normals (since the 2020 vintage) | Climate predictors that help match pixels to plots grown in similar conditions |

A **random forest** model, built separately for each LANDFIRE zone, finds the most similar plot for each pixel. [Chapter 2](./02-understanding-tm#how-plot-data-is-imputed-light-methods-overview) explains how.

The **core output** is a raster of imputed plot identifiers (`TM_ID`). It comes with:

- a **raster attribute table** of plot-level attributes calculated from FIA: forest type and stand size (each as calculated by FIA and as recorded by the field crew), live tree basal area, live and dead trees per acre, live and dead volume, live and standing dead biomass, carbon (live, standing dead, and down dead), stocking (all live trees and growing stock), quadratic mean diameter (QMD), stand density index (SDI), live canopy cover, and stand height. The exact set varies slightly by vintage (see [Chapter 3](./03-how-to-access-data#differences-that-matter-in-practice));
- a **tree table** listing every tree on every imputed plot; and
- the plot control number (`PLT_CN`), which links each pixel to the **full FIA database**.

Vintages: **2009** (western US only), **2014**, **2016**, **2020**, **2022**, and **2023**. See [Version comparison](./03-how-to-access-data#version-comparison).

TreeMap is developed by the USDA Forest Service Rocky Mountain Research Station's Missoula Fire Sciences Laboratory, together with the Forest Service Geospatial Office (FSIC-GO), RedCastle Resources, and FIA. The production code is public at [firelab/gtac-treemap](https://github.com/firelab/gtac-treemap).

## What questions can it answer?

TreeMap was originally built to estimate **forest carbon at risk from wildfire**, and its response variables were chosen with that in mind. Published and reported uses since then include:

- **Wildfire and fuels:** identifying hot spots for reducing the risk of wildfire-caused carbon loss in western US conifer forests, using stand density index calculated for each pixel from the TreeMap 2014 tree list (Peeler et al. 2023), and fuel treatment and fuel reduction planning (Riley et al. 2022, *J. For.*; RDA metadata for TreeMap 2016). The first version was built as input to national-scale wildfire simulations (Riley et al. 2016).
- **Snag hazard:** a national map of snag hazard, based on the density and height of dead trees, used to reduce risk to firefighters during wildland fire incidents (Riley et al. 2022, *Forests*; Risk Management Assistance Dashboard). This use drove the improvements to disturbance mapping in TreeMap 2016 (Riley et al. 2022, *J. For.*).
- **Carbon:** 30 m maps of stand density index and relative density for carbon stewardship, built by joining FIA data to the TreeMap 2016 raster (Chivhenge et al. 2025); projecting how western US forest carbon storage changes with 2 °C of warming, starting from TreeMap 2016 carbon density (Hurteau et al. 2025); and carbon inventory in both the public and private sectors (Riley et al. 2022, *J. For.*; RDA metadata for TreeMap 2016 and 2023).
- **Forest management and planning:** trade-offs between National Forest harvest targets and fuel management across 79 western National Forests, using the first-version tree lists (Riley et al. 2016) in the Forest Vegetation Simulator (FVS) to estimate volume and simulate thinning (Ager et al. 2019). Two more uses are known through personal communications cited by Riley et al. (2021): regional habitat-type inventories by land managers, and modelling the hydrologic effects of fuel treatment.
- **Map evaluation:** a comparison of 10 aboveground biomass maps in Oregon against FIA plots and stand surveys. TreeMap 2016 was more accurate than BIGMAP at county and FIA-hexagon scales, while BIGMAP did better at stand and plot scales (Hudak et al. 2026).

The authors also suggest uses that have not been reported yet: modelling how surface roughness affects wind, modelling how fuel treatments affect future vegetation and fire risk, and species envelope modelling (Riley et al. 2021). Full citations are in [References](./09-references#applications-of-treemap).

Questions TreeMap is well suited for:

- *How much aboveground live carbon, biomass, or net volume is in this 10,000-acre ownership, this ranger district, or this county?*
- *Where are the high-density stands (basal area, trees per acre, SDI) in a planning area, and what forest types are they?*
- *Where is standing dead material (dead trees per acre, standing dead carbon) concentrated?*
- *What tree list should I use as a starting point for fire, fuel, or growth models across a landscape?*
- *What would this landscape look like in 20 years under a treatment scenario?* (TreeMap + FVS)

How to use it well:

- **Work at project, landscape, or regional scale.** The authors recommend against drawing conclusions about individual pixels. Errors in the LANDFIRE inputs get larger at finer scales and carry into TreeMap.
- **Be careful with change over time.** The 2020, 2022, and 2023 vintages share the same models, and many pixels are identical between them. LANDFIRE also advises against comparing the same pixel across its versions. TreeMap vintages are snapshots, not a calibrated time series.
- **Know what it replaces and what it doesn't.** TreeMap fills the gaps between FIA plots. It does not replace FIA's statistically designed estimates for states or the nation.
- **Check the use against what has been validated.** The RDA metadata asks users to test TreeMap for questions beyond those it was validated for. See [Caveats](./07-caveats).

## What sets TreeMap apart?

- **It predicts a plot, not an attribute.** Some other national products impute one attribute at a time (e.g., live basal area in one product, species in another), or publish only summary metrics. BIGMAP, for example, reports number of trees, basal area, and biomass without individual tree records. TreeMap predicts an FIA plot identifier, so each pixel gets a complete set of field measurements.
- **Attributes are internally consistent.** All values at a pixel come from the same real plot, so basal area, trees per acre, species, and carbon always fit together. Products that impute attributes separately cannot guarantee this, and may produce combinations that could not occur in nature.
- **A tree list behind every pixel.** You can calculate any metric that can be derived from a tree list, such as species composition by basal area or trees above a chosen diameter, and map it back to the raster.
- **A direct link to FIA.** `PLT_CN` connects each pixel to everything FIA measured on that plot visit: trees, conditions, down woody material, litter and duff, and more. The link also gives access to FIA data in FVS-ready format.
- **Wall-to-wall coverage at 30 m, in step with LANDFIRE.** It covers all forested land in CONUS at 30 m. Because LANDFIRE layers are the target data, TreeMap stays consistent with LANDFIRE-based fire modelling, including national fire risk products.
- **The method keeps improving.**
  - 2014 added disturbance.
  - 2016 made disturbance a response variable and added the raster attribute table.
  - 2020+ added Daymet climate and the species ride-along fix, which reduces implausible species assignments.
- **Free and open.** The data are available through the USDA Forest Service Research Data Archive, the Raster Data Gateway, and the Google Earth Engine catalog, and can be used without additional permissions or fees. The production code is open source.

---

**Sources:** Riley et al. 2016 (*Ecosphere*); Riley et al. 2021 (*Scientific Data*); Riley et al. 2022 (*Journal of Forestry*); Riley et al. 2026 (*ESSD* preprint, [doi:10.5194/essd-2026-633](https://doi.org/10.5194/essd-2026-633)); USFS Research Data Archive metadata; Google Earth Engine catalog entry *USFS TreeMap 2023-1*; [firelab/gtac-treemap](https://github.com/firelab/gtac-treemap). The full list is in [References](./09-references).
