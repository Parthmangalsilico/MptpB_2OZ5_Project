# 12_MMGBSA — Input

The input is the ten production trajectories of step `10_MD`, together with their topologies and index files. Those live on the simulation server (server 2, user `platform`) and are not stored in the project: each run needs its `.tpr`, the centred `.xtc`, `topol.top` and `index.ndx`, which together run to tens of gigabytes.

| What | Where it comes from |
|---|---|
| `md_<tag>_<round>.tpr`, `md_<tag>_<round>_center.xtc` | the ten MD runs of step 10 |
| `topol.top`, `index.ndx` | the system setup of each MD run |
| `mmgbsa.in` | the gmx_MMPBSA settings: generalized Born, 298.15 K |

The command run in each of the ten run folders:

```
gmx_MMPBSA -O -i mmgbsa.in -cs <tpr> -ci index.ndx -cg 1 13 -ct <centred xtc> \
           -cp topol.top -o results/FINAL_RESULTS_MMPBSA_<tag>_<round>.dat \
           -eo results/FINAL_RESULTS_MMPBSA_<tag>_<round>.csv
```

Groups 1 and 13 are the protein and the ligand; the resulting masks are `:1-276` for the receptor and `:277` for the ligand, recorded in the header of every `.dat` file.

Data only. The script that turned the results into the tables is `make_mmgbsa_table.py` at the top level of PROJECT_BY_STEP; what the step produced is in `../Output/`.
