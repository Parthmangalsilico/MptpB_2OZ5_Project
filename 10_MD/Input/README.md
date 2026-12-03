# 10_MD — Input

The GROMACS run inputs (.gro, .top, .tpr, .mdp) were produced and kept on the simulation server and are not stored here; output/ holds the analysis files extracted from the trajectories.

| File or folder | Where it comes from |
|---|---|
| `receptor_H_thiolate.pdb` | protonated receptor from step 02 |
| `narrowing_28_and_md_set_4.csv` | the list that names the 4 compounds chosen for MD |

Data only: this folder is what the step consumed, and `../Output/` is what it produced. The code that turned one into the other is not in this repository; it lives with the full project, which also keeps the discarded and superseded steps.
