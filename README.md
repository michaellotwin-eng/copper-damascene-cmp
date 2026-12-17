# Line geometry and surface loss in copper planarization

**[Read the full paper (PDF)](paper.pdf)**

## Introduction

Chemical mechanical planarization removes excess copper from a patterned dielectric. Polishing can leave a copper line below its neighboring oxide, a defect called dishing. The oxide itself can also lose thickness through erosion. A layout rule based on metal coverage treats fine and coarse arrays alike when the copper fraction is equal. This comparison tests that assumption separately for each response.

## Methodology

The analysis used Park et al. [1], experiment 2, single-step process S, vertical lines on mask 2b. The arrays span the widest shared pitch range in the two figures. Line and space both increased from 10 to 500 µm. Both arrays used S2 consumables, 3 psi down force, 2.85 psi back pressure, 285 rpm and a nominal zero-overpolish target. Each plotted point averaged nine dies.

Four cross markers were extracted from the vector plots using logarithmic pitch and linear response coordinates. The authors normalized each response to its own maximum. Profilometry measured copper recess and optical thickness readings measured oxide loss. Half a marker height plus a frame stroke gave a rounded reading allowance of ±0.02 per point. Opposing endpoint shifts give ±0.04 per difference.

## Results

Coarse minus fine gave +0.81 for dishing and −0.98 for erosion. Both signs survive doubling the graphical allowances. Any density-only rule returns a single value for both arrays. At least one absolute error must reach half their separation, even if the prediction is placed exactly midway. Subtracting 0.04 from each separation before halving gives conservative lower bounds of 0.38 and 0.46 after rounding down.

*Separate response scales for two arrays at equal copper coverage*

| Pitch | Line width | Copper fraction | Dishing | Erosion |
|---|---|---|---|---|
| 20 µm | 10 µm | 0.50 | 0.19 | 1.00 |
| 1,000 µm | 500 µm | 0.50 | 1.00 | 0.02 |

## Discussion

The separate normalizations prevent adding the two outcomes or ranking their physical magnitudes. Width, space and edge frequency changed together. Local clearing time could also differ. Selecting the widest contrast after inspecting the plots supports a counterexample but cannot estimate average performance on unfamiliar layouts. The separate density sweep at one pitch does not resolve that limitation.

## Conclusion

A density-only rule cannot represent both layouts. A useful validation mask would repeat several copper fractions at three or more pitches, with an entire pitch withheld from fitting. Registered measurements in nanometers would permit separate tests of copper recess and dielectric loss.

## References

1. T. Park et al. Pattern and Process Dependencies in Copper Damascene Chemical Mechanical Polishing Processes. VMIC, Santa Clara (1998), Table 1b and Figs. 5–6, right panels.

## Supporting analysis

[One-page memo](memo.pdf) · [Four digitized points](digitized.csv) · [Python analysis](study.py) · [Source PDF, page 5](https://boning.mit.edu/wp-content/uploads/2022/11/Pattern-and-Process-Dependencies-in-Copper-Damascene-Chemical-Mechanical-Polishing-Processes.pdf#page=5)

<details>
<summary>Detailed measurements, assumptions and source notes</summary>

![Separate normalized comparisons for copper dishing and oxide erosion at 20 and 1,000 micrometers pitch](matched-pitches.png)

### Experimental data and selection criteria

T. Park et al., *Pattern and Process Dependencies in Copper Damascene Chemical Mechanical Polishing Processes*, VMIC, Santa Clara, June 1998. See Table 1b and §II for conditions and metrology, §III for normalization, and Figures 5 and 6 for the data.

The 20 and 1,000 µm pitches span the widest common range available for both outcomes in the single-step S series. Smaller pitches appear only in the dishing data. The pair was selected after visual inspection to test whether a density-only rule admits a counterexample. The magnitude of this contrast does not estimate an average effect across layouts.

| Mask 2b, vertical lines | Fine | Coarse |
|---|---:|---:|
| Nominal pitch | 20 µm | 1,000 µm |
| Copper width | 10 µm | 500 µm |
| Oxide space | 10 µm | 500 µm |
| Copper fraction | 0.50 | 0.50 |
| Fig. 5 right, normalized copper dishing | 0.19 | 1.00 |
| Fig. 6 right, normalized oxide erosion | 1.00 | 0.02 |

Both arrays were processed under experiment 2, process S (×), S2 consumables, 3 psi down force, 2.85 psi back pressure, 285 rpm orbital speed and a target of 0% overpolish. The authors do not specify the elapsed time or proprietary consumable details. A common clearing target does not ensure equal local time after clearing.

* **Dishing** measures how far the copper low point lies below the adjacent final oxide surface. The authors used a Tencor P10 profilometer.
* **Erosion** measures oxide thickness lost between deposition and the final surface. The authors used a Tencor UV1250 optical tool.

Each marker averages nine dies at a site. Each plot is normalized to its own observed maximum. A reading of 1.00 means the largest plotted response, **not** removal of the entire layer. Separate normalization precludes summing the responses or comparing their absolute physical magnitudes.

### Digitization and uncertainty

The CSV records the source, panel, marker, mask, recipe, instrument, axes and bounds for each reading. All `_pt` coordinates are PDF points measured from the lower left. With the pinned PDFium binding, `cross_index` is the zero-based index of the first diagonal in the page's object list. Its next object supplies the second diagonal. The S crosses appear after the M stars, which also have vertical and horizontal strokes. This distinguishes the nearly superimposed marks at 1,000 µm in Figure 6. The script uses the center of both diagonal bounding boxes and checks their agreement.

* The frame centerlines correspond to page 5, objects 292–295 (Fig. 5) and 764–767 (Fig. 6). The logarithmic x ranges are 1–1,000 and 10–1,000 µm respectively. Pitch was interpolated linearly in log10 space between the frame edges. The fine readings recover 20.009 and 19.992 µm. The geometry follows the nominal tick values. The visual x bounds are obtained by dividing or multiplying `x_read_um` by `x_factor`, derived from half a marker width plus one frame stroke on the log axis. This describes reading precision, not fabrication tolerance.
* Each linear y axis follows `normalized = (y_pt - bottom_pt) / (top_pt - bottom_pt)`. Extra digits in the CSV support recalculation. Reported estimates are rounded to two decimals.
* The reading allowance equals half a marker height plus one frame stroke, divided by plot height. For dishing this is (2.34 + 0.40)/141.15 and for erosion (2.47 + 0.42)/149.18. Rounding each up to the next hundredth gives **±0.02**. These deliberately conservative visual allowances exclude process, measurement and sampling variation.
* Contrasts are defined as coarse minus fine within each panel. The sum of the two endpoint allowances gives a conservative **±0.04** per difference. The observed changes are **+0.81** and **−0.98**. Even doubling the reading allowance leaves both signs unchanged. The figure clips whiskers at 0 and 1. The test retains the whole allowance.

### Implications for density-based predictions

Any density-only function must return the same value for these two layouts under fixed conditions. At least one absolute error must be at least half their separation. Even after subtracting both reading allowances, that lower bound is **0.38 for dishing** and **0.46 for erosion**, rounded down. This holds even for a nonlinear rule.

The pitch sweep varies geometry only at 50% copper. The separate density sweep varies fraction only at 250 µm pitch. Holding out the 250 µm group leaves no density variation for training. Holding out another pitch tests only one density. A curve fit along the 50% slice could describe interpolation, but it would not test whether adding geometry improves a density rule across densities. The published averages also lack wafer-level scatter. No model fit, significance test or random point split is used here.

For periodic lines, fraction = width / pitch and pitch = width + space. Width and space both increased 50-fold. Edge count per unit distance also changed, and site surroundings may differ. The data identify a **layout-scale difference** without isolating pitch as the cause.

### Proposed verification experiment

Two adjacent 5 × 5 mm fields would contain 250 periods of 10/10 µm lines and spaces and five periods of 500/500 µm lines and spaces, respectively. Each field would contain a central copper line and identical outer dummy fill. Alternating field positions across dies would reduce positional bias. The design requires matched stack, orientation, polishing conditions and endpoint criteria, with recorded clearing and stop times and measurements of the printed dimensions.

Central copper recess and oxide loss would be measured in nanometers by profilometry and registered pre- and post-polish thickness measurements, respectively. Within-die differences would be averaged by wafer. An initial three independently polished wafers would provide a pilot estimate of variation for replication planning. For each response, an uncertainty interval wholly outside the specified tolerance band would indicate a consequential difference. An interval within the band would support local equivalence. Partial overlap would remain inconclusive.

A separate predictive validation study would require several densities repeated at three or more pitches with an entire pitch withheld from fitting.

</details>

## Reproduction

The following commands assume Python 3.12 and the repository root as the working directory. The default run checks the CSV against the saved coordinates, prints the paired results and regenerates both the PNG and the one-page PDF offline after installation.

```sh
python -m pip install -r requirements.txt
python study.py
```

Repeating the digitization requires the [original MIT PDF](https://boning.mit.edu/wp-content/uploads/2022/11/Pattern-and-Process-Dependencies-in-Copper-Damascene-Chemical-Mechanical-Polishing-Processes.pdf) saved as `park.pdf`. This rewrites the CSV and regenerates the outputs. The source file is fingerprinted because a different PDF export can reorder the vector objects.

```sh
python study.py --source park.pdf
```

## License

The original code and documentation are available under the [MIT License](LICENSE). The source paper and its underlying measurements remain subject to their original terms.
