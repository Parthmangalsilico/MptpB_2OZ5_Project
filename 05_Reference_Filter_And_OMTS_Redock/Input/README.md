# 05_Reference_Filter_And_OMTS_Redock — Input

The five omts_start_*.pdbqt files are the independent random starting points used to set the cut-off.

| File or folder | Where it comes from |
|---|---|
| `omts_crystal_heavy.mol` | produced or supplied for this step |
| `omts_crystal_heavy.pdb` | produced or supplied for this step |
| `omts_template.smi` | produced or supplied for this step |
| `omts_start_1.pdbqt` | produced or supplied for this step |
| `omts_start_2.pdbqt` | produced or supplied for this step |
| `omts_start_3.pdbqt` | produced or supplied for this step |
| `omts_start_4.pdbqt` | produced or supplied for this step |
| `omts_start_5.pdbqt` | produced or supplied for this step |
| `rec_boss.pdbqt` | receptor from step 02 |
| `omts_277_proximal.pdb` | crystal co-crystal ligand from step 02 |
| `library_molecules_ranked_by_site_affinity.csv` | ranked molecules from step 03 |

Data only: this folder is what the step consumed, and `../Output/` is what it produced. The code that turned one into the other is not in this repository; it lives with the full project, which also keeps the discarded and superseded steps.
