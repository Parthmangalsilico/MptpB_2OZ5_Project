# 06_Consensus_Ex32 — Input

selection.csv and ligandlist_consensus.txt are outputs: they record which 666 ligands this step chose to redock.

| File or folder | Where it comes from |
|---|---|
| `rec_boss.pdbqt` | receptor from step 02 |
| `all_ligand_entries.csv` | docked ligand entries from step 03 |
| `library_molecules_ranked_by_site_affinity.csv` | ranked molecules from step 03 |

Data only: this folder is what the step consumed, and `../Output/` is what it produced. The code that turned one into the other is not in this repository; it lives with the full project, which also keeps the discarded and superseded steps.
