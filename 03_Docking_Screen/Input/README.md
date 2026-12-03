# 03_Docking_Screen — Input

rerun_boss/ holds the docking setup actually sent to the server: the config, the packed ligands and the id maps.

| File or folder | Where it comes from |
|---|---|
| `rerun_boss` | produced or supplied for this step |
| `rec_boss.pdbqt` | receptor from step 02 |
| `final_library_3d_mmff94.sdf` | 3D library from step 01 |
| `mptpb_actives_3d_mmff94.sdf` | 3D known actives from step 01 |

Data only: this folder is what the step consumed, and `../Output/` is what it produced. The code that turned one into the other is not in this repository; it lives with the full project, which also keeps the discarded and superseded steps.

<!-- PACKED:BEGIN -->

**Packed for GitHub.** These items are stored zipped to keep the repository small. Unzip them in place to use them.

- `final_library_3d_mmff94.sdf.zip` — the 3D library copied from step 01, the ligands that were docked (44.0 MB unpacked)

<!-- PACKED:END -->
