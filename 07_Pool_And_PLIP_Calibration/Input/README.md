# 07_Pool_And_PLIP_Calibration — Input

plip_pool/ligs/ and receptor_plip.pdb are built by this step, so they are outputs.

| File or folder | Where it comes from |
|---|---|
| `library_molecules_ranked_by_site_affinity.csv` | ranked molecules from step 03 |
| `all_ligand_entries.csv` | docked ligand entries from step 03 |
| `molecules_passing_omts_cutoff.csv` | the 459 reference-filter molecules from step 05 |
| `receptor_H_thiolate.pdb` | protonated receptor from step 02 |

Data only: this folder is what the step consumed, and `../Output/` is what it produced. The code that turned one into the other is not in this repository; it lives with the full project, which also keeps the discarded and superseded steps.
