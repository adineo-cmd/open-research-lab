## Problem Title

Are the uncatalogued high-proper-motion Gaia DR3 sources new ultracool dwarfs?

## Domain

Physical Sciences

## Field

Physical Sciences / Physics & Astronomy

## Exact Problem Statement

From a full-sky Gaia DR3 query with |pm| > 150 mas/yr, G < 20, RUWE < 1.4 and a measured parallax, there are 130,318 sources. After excluding objects listed in the Gaia Catalogue of Nearby Stars, the Kirkpatrick 2024 20-pc census and SIMBAD ultracool/white-dwarf spectral classes, and after applying the colour/pseudocolour cut (bp_rp > 2.5, H = G + 5 log10(pm) > 16), 1,385 candidate ultracool-dwarf-like sources remain.

The open question is: what fraction of these 1,385 sources are genuinely ultracool dwarfs not previously catalogued, and how many are artefacts, contaminants or misclassified objects?

Success condition: a follow-up programme (spectroscopy or multi-epoch photometry) that assigns a spectral type or a firm rejection to a stated sample, with the selection function and query reproducible. A computational re-analysis alone cannot settle it.

## Verification Tier

Hybrid / wet lab

## Authoritative Source

- Gaia DR3, https://gea.esac.esa.int/archive/ (source catalogue and proper motions).
- Smart et al. 2021, Gaia Catalogue of Nearby Stars, VizieR I/364/gcns.
- Kirkpatrick et al. 2024, ApJS 271, 55 (20-pc census), VizieR J/ApJS/271/55.

## Optional Notes / Known Partial Progress

Our laboratory completed the full-sky harvest in 4,096 indexed source_id chunks (130,318 unique rows; 1,801 overlap duplicates removed; zero failed chunks). The exclusion sets and vetting decisions are recorded, with query logs.

- 62,389 of 130,318 sources (47.9%) excluded as already known.
- 1,385 candidates survive the ultracool-like cut.
- Third-epoch SDSS blink comparison corroborates 18 of 35 candidates.
- Karpov 2025 cross-check: 0 of 621 overlaps, i.e. complementarity with that catalogue.
- WISE re-photometry of two downgraded candidates is recorded.

Record: https://github.com/adineo-cmd/open-research-lab/blob/main/astronomy/high-pm-survey/RESULTS.md

This is an open observational question, not a solved result. Nothing here claims the candidates are confirmed discoveries.
