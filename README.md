# CellDrift

Does aging make individual cells noisier, or make animals diverge from one another?

Pooled single-cell analyses cannot tell these apart: cells from many animals are analyzed together, so cell-to-cell variation within an animal and variation between animals collapse into one number. This project separates them using a per-mouse design, and additionally measures whether cell type identity blurs with age.

Spleen B and T cells from Tabula Muris Senis (FACS / Smart-seq2).

## Data

13 mice: six at 3 months, three at 18 months, four at 24 months.

| | cells per mouse (raw) | downsampled to |
|---|---|---|
| B cells | 116 – 272 | 116 |
| T cells | 33 – 87 | 33 |

Downsampling equalizes each animal's contribution. Without it, mice with more cells yield more stable CV estimates, and cell yield is not evenly distributed across ages.

18-month mice are excluded from the spread analyses — three animals is too few to estimate a spread from.

## Two arms, two gene sets

The arms use different gene filters, deliberately.

**Variability arm — 20% detection, intersected across cell types.** 2428 genes; 2407 after dropping 21 absent in at least one mouse. The strict threshold keeps only genes measured reliably enough for CV estimates.

**Identity arm — 2% detection, intersected.** 8863 genes. The 20% intersection requires a gene to clear detection in *both* cell types, which selects against markers by construction: a marker is high in one type and low in the other. Cd79a does not survive 20%.

## Variability

Counts normalized by library size to 10,000 per cell. CV computed per gene per mouse (ddof=1). LOWESS fit to log10(CV²) against log10(mean expression), frac=0.3; residuals from that curve are the variability measure, corrected for low-expression genes appearing noisier for counting reasons.

**Within-mouse** — residual distributions compared between 3m and 24m. Detection established empirically: the six young mice are split 4-vs-2 in all 15 ways, each split containing no age effect by construction, giving the range of differences the design produces by chance.

| | observed | null max | |
|---|---|---|---|
| B, median | 0.0059 | 0.0045 | exceeds |
| B, mean | 0.0055 | 0.0075 | inside |
| T, median | 0.0066 | 0.0076 | inside |
| T, mean | 0.0091 | 0.0118 | inside |

Median reported rather than mean, on the strength of this comparison rather than convention. Mean and median disagree in direction in 13 of 15 B null splits and 12 of 15 T splits, so that disagreement carries no age information.

The B result is marginal and in the unexpected direction (old slightly *less* variable). Reported as no interpretable change.

**Between-mouse** — for each gene, SD of the per-mouse residuals within an age group; distributions compared across ages. All 15 four-mouse subsets of the young group enumerated so group sizes match.

| | 24m | 3m subsets |
|---|---|---|
| B | 0.1130 | 0.0907 – 0.1000 |
| T | 0.1578 | 0.1276 – 0.1403 |

All 15 subsets below the 24m value in both arms.

Residuals insensitive to the LOWESS smoothing parameter (r > 0.999 across frac values). Seeds 0–3 verified.

## Identity

Markers selected by Cohen's d — difference in per-cell-type mean expression over pooled SD — computed on young mice only, so the standard is young-defined. Top 300 by absolute value; Cd79a scores 2.4.

Two young mice build the B and T centroids. The remaining four young are compared against the four old, so group sizes match.

Per cell: Euclidean distance to its own centroid minus distance to the other type's centroid. Negative means intact identity. Euclidean rather than cosine because library-size normalization has already removed technical magnitude differences, so remaining magnitude is biological. Subtraction rather than ratio, which would explode near zero and is asymmetric.

Mean gap per mouse, grouped by age for each reference pair. Margin = old minus young.

All 15 two-mouse reference combinations enumerated, with centroids and comparison group rebuilt each iteration. There is no randomness in this arm — the enumeration is what replaces seeding.

**Results.** All 15 margins positive in both arms. B margins 1.2 – 27.5, strongly reference-dependent. T margins 13.5 – 40.3, twelve of fifteen between 29 and 40 — larger and tighter than B despite fewer cells per mouse.

Marker count swept at 100, 300, 500: positive throughout.

Sex check: the old group is all male, the young group mixed. Six reference combinations from the four young males, remaining two males against the four old males. All six positive in both arms. Directional claim only — margins widen partly because one young outlier drops out.

**Open.** Under a *median* per-mouse summary instead of a mean, T holds across all pairs but B reverses in 13 of 15. Unresolved.

## Known limitations

- Single tissue, single dataset.
- Markers selected using all six young mice, including whichever two later serve as reference. Likely biases *toward* the finding — young cells separate well on genes chosen to separate young cells. Per-iteration reselection was rejected because it produces 15 non-comparable gene spaces.
- Mechanism untestable here. Relative movement toward the other centroid could reflect individual cells changing regulation or a shift in subtype composition; TMS spleen annotation has no subtype resolution.
- T arm underpowered at 33 cells per mouse.
- Between-mouse arm has no null distribution, only the group-size control.
- The per-mouse outlier diagnostic was run on one reference pair only.

## Data source

Tabula Muris Senis, FACS / Smart-seq2.
# CellDrift

Does aging make individual cells noisier, or make animals diverge from one another?

Pooled single-cell analyses cannot tell these apart: cells from many animals are analyzed together, so cell-to-cell variation within an animal and variation between animals collapse into one number. This project separates them using a per-mouse design, and additionally measures whether cell type identity blurs with age.

Spleen B and T cells from Tabula Muris Senis (FACS / Smart-seq2).

## Data

13 mice: six at 3 months, three at 18 months, four at 24 months.

| | cells per mouse (raw) | downsampled to |
|---|---|---|
| B cells | 116 – 272 | 116 |
| T cells | 33 – 87 | 33 |

Downsampling equalizes each animal's contribution. Without it, mice with more cells yield more stable CV estimates, and cell yield is not evenly distributed across ages.

18-month mice are excluded from the spread analyses — three animals is too few to estimate a spread from.

## Two arms, two gene sets

The arms use different gene filters, deliberately.

**Variability arm — 20% detection, intersected across cell types.** 2428 genes; 2407 after dropping 21 absent in at least one mouse. The strict threshold keeps only genes measured reliably enough for CV estimates.

**Identity arm — 2% detection, intersected.** 8863 genes. The 20% intersection requires a gene to clear detection in *both* cell types, which selects against markers by construction: a marker is high in one type and low in the other. Cd79a does not survive 20%.

## Variability

Counts normalized by library size to 10,000 per cell. CV computed per gene per mouse (ddof=1). LOWESS fit to log10(CV²) against log10(mean expression), frac=0.3; residuals from that curve are the variability measure, corrected for low-expression genes appearing noisier for counting reasons.

**Within-mouse** — residual distributions compared between 3m and 24m. Detection established empirically: the six young mice are split 4-vs-2 in all 15 ways, each split containing no age effect by construction, giving the range of differences the design produces by chance.

| | observed | null max | |
|---|---|---|---|
| B, median | 0.0059 | 0.0045 | exceeds |
| B, mean | 0.0055 | 0.0075 | inside |
| T, median | 0.0066 | 0.0076 | inside |
| T, mean | 0.0091 | 0.0118 | inside |

Median reported rather than mean, on the strength of this comparison rather than convention. Mean and median disagree in direction in 13 of 15 B null splits and 12 of 15 T splits, so that disagreement carries no age information.

The B result is marginal and in the unexpected direction (old slightly *less* variable). Reported as no interpretable change.

**Between-mouse** — for each gene, SD of the per-mouse residuals within an age group; distributions compared across ages. All 15 four-mouse subsets of the young group enumerated so group sizes match.

| | 24m | 3m subsets |
|---|---|---|
| B | 0.1130 | 0.0907 – 0.1000 |
| T | 0.1578 | 0.1276 – 0.1403 |

All 15 subsets below the 24m value in both arms.

Residuals insensitive to the LOWESS smoothing parameter (r > 0.999 across frac values). Seeds 0–3 verified.

## Identity

Markers selected by Cohen's d — difference in per-cell-type mean expression over pooled SD — computed on young mice only, so the standard is young-defined. Top 300 by absolute value; Cd79a scores 2.4.

Two young mice build the B and T centroids. The remaining four young are compared against the four old, so group sizes match.

Per cell: Euclidean distance to its own centroid minus distance to the other type's centroid. Negative means intact identity. Euclidean rather than cosine because library-size normalization has already removed technical magnitude differences, so remaining magnitude is biological. Subtraction rather than ratio, which would explode near zero and is asymmetric.

Mean gap per mouse, grouped by age for each reference pair. Margin = old minus young.

All 15 two-mouse reference combinations enumerated, with centroids and comparison group rebuilt each iteration. There is no randomness in this arm — the enumeration is what replaces seeding.

**Results.** All 15 margins positive in both arms. B margins 1.2 – 27.5, strongly reference-dependent. T margins 13.5 – 40.3, twelve of fifteen between 29 and 40 — larger and tighter than B despite fewer cells per mouse.

Marker count swept at 100, 300, 500: positive throughout.

Sex check: the old group is all male, the young group mixed. Six reference combinations from the four young males, remaining two males against the four old males. All six positive in both arms. Directional claim only — margins widen partly because one young outlier drops out.

**Open.** Under a *median* per-mouse summary instead of a mean, T holds across all pairs but B reverses in 13 of 15. Unresolved.

## Known limitations

- Single tissue, single dataset.
- Markers selected using all six young mice, including whichever two later serve as reference. Likely biases *toward* the finding — young cells separate well on genes chosen to separate young cells. Per-iteration reselection was rejected because it produces 15 non-comparable gene spaces.
- Mechanism untestable here. Relative movement toward the other centroid could reflect individual cells changing regulation or a shift in subtype composition; TMS spleen annotation has no subtype resolution.
- T arm underpowered at 33 cells per mouse.
- Between-mouse arm has no null distribution, only the group-size control.
- The per-mouse outlier diagnostic was run on one reference pair only.

## Data source

Tabula Muris Senis, FACS / Smart-seq2.
