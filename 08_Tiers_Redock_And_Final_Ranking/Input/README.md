# 08_Tiers_Redock_And_Final_Ranking — Input

tier_redock/vina32_out and vinardo32_out hold only the 232 molecules docked by this step; the other 349 come from step 06 and are in `Input/`.

| File or folder | Where it comes from |
|---|---|
| `pool_manifest.csv` | the 2,418-complex manifest from step 07 |
| `plip_pool_features.csv` | PLIP features from step 07 |
| `molecules_passing_omts_cutoff.csv` | the 459 reference-filter molecules from step 05 |
| `vina32_out` | Vina poses from step 06 (349 molecules reused) |
| `vinardo32_out` | Vinardo poses from step 06 (349 molecules reused) |
| `rec_boss.pdbqt` | receptor from step 02 |

Data only: this folder is what the step consumed, and `../Output/` is what it produced. The code that turned one into the other is not in this repository; it lives with the full project, which also keeps the discarded and superseded steps.

<!-- PACKED:BEGIN -->

**Packed for GitHub.** These items are stored zipped to keep the repository small. Unzip them in place to use them.

- `vina32_out.zip` — 663 Vina poses copied from step 06 (17.3 MB unpacked)
- `vinardo32_out.zip` — 663 Vinardo poses copied from step 06 (17.3 MB unpacked)

<!-- PACKED:END -->
