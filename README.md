[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rohanpauldev/seasons-of-permberley/blob/main/Seasons_of_Pemberley.ipynb)

# Seasons of Pemberley

*A year in satellite data, and when it goes quiet.*

> A season is not less real for having gone unrecorded.

Four English estates that appeared in the 2005 film of *Pride & Prejudice* (Chatsworth, Stanage Edge, Stourhead, Burghley) are followed through 2024 with open satellite data. The notebook estimates green-up, peak and brown-down from Sentinel-2 NDVI, and measures something less often reported: how many days the satellites could not see each place, and how firmly each seasonal date can therefore be stated.

## What it does

- Finds Sentinel-2 ARD (Defra / JNCC) and EOCIS Sentinel-3B land surface temperature through the EO Data Hub STAC catalogue with `pyeodh`.
- Reads small windows from cloud-hosted COGs and Kerchunk-referenced NetCDF, without downloading whole scenes.
- Applies both quality masks, screens low NDVI outliers, and never interpolates across long gaps.
- Reports green-up, peak and brown-down with bracketing checks, a 30/50/70% sensitivity test and a literal "N of 5 checks passed" scorecard (a reading aid, not a confidence level).
- Measures the "observation void": the longest stretch without a usable observation in each month, and the share of clear-sky temperature days.

## Main findings (2024, 500 m buffers)

- Usable Sentinel-2 dates are scarce: 12 to 20 per site, 17% to 47% of the dates on which scenes exist.
- The longest unobserved stretches are 49 to 77 days and fall at different times of year at different sites.
- Stanage Edge greens up five to six weeks after the three lowland estates, but with one year and one site per landscape this is an observation, not a general result.
- Summer clear-sky temperature days: 8 to 14 of 92. Site-versus-region temperature differences are within +/-0.2 C and smaller than the product's reported uncertainty, so no conclusion is drawn.

## Running it

```
pip install -r requirements.txt
jupyter lab Seasons_of_Pemberley.ipynb
```

The notebook reads the public EO Data Hub catalogue and needs no credentials, but it does need network access to it. The saved notebook contains the outputs of a complete run. A fresh run may give slightly different numbers if the archives or package versions change. Edit `SITES` in the configuration cell to analyse other places.

## Data and licences

- Sentinel-2 ARD: Defra and JNCC, Open Government Licence v3.0 (contains modified Copernicus Sentinel data).
- EOCIS daily land surface temperature, Sentinel-3B, v4.00: University of Leicester / EOCIS, CC BY 4.0.
- Code: MIT (`LICENSE`). Text and figures: CC BY 4.0.
- Quotations from Jane Austen's *Pride and Prejudice* (1813) are public domain. No material from the film is used.

## Limits

One year, one acquisition time for temperature, a 1 km thermal product against 10 m optical data, and a cloud mask that the product documentation itself describes as imperfect. Dates are satellite-derived estimates, not field-validated measurements. The notebook lists further limitations in its final section.
