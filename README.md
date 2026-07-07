# Jefferson County Wildfire Ignition-Risk Viewer

**Live map:** https://kate-cha.github.io/jeffco-fire-viewer/

An interactive map of where wildfires are likely to **start** (ignition risk),
distinct from where they burn or spread. Part of the NSF **ACE-FIRES** project
(AI-empowered Communities for Early detection of wildland Fire Ignition and
Resource-Efficient Suppression), Aim 2.

- **Model version:** v0.4 — cause-separated human + lightning ignition model.
  Human-ignition held-out AUC ≈ 0.75 out-of-record (vs 0.27 for the USFS
  national benchmark as an ignition predictor).
- **This repo hosts only the rendered viewer** (`index.html`). The pipeline
  that generates it is maintained separately.

## Important caveats

- **Research prototype — not operational guidance.**
- Scores are **relative** risk (a ranking), not calibrated probabilities.
- The **human-ignition layer is the strong, validated component**; the
  **lightning layer is weak and its data-source license is pending review** —
  interpret it with caution.

## Data sources

FPA-FOD / WFIGS fire records, LANDFIRE fuels, USGS 3DEP terrain, gridMET
climate, US Census (TIGER roads, LODES workplace population), OpenStreetMap
(ODbL), Microsoft Building Footprints, NLDN/SWDI lightning. Not affiliated
with any agency.
