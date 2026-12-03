# MptpB (2OZ5) — final protocol


Structure-based virtual screening of *Mycobacterium tuberculosis* MptpB (PDB 2OZ5, chain B) against a ChEMBL-only library, ending in 100 ns duplicate molecular dynamics and alchemical free-energy calculations on four candidates and the co-crystal ligand.

This folder is **the protocol that produced the reported results**. One folder per step, each with the data that went in and the data that came out:

```
<step>/
    STEP_INFO.md   what the step did and what its results mean
    Input/         the data the step consumed, with a README.md saying where each file came from
    Output/        the data the step produced
```

Where a step's input is an earlier step's output, the file is copied in, so every step stands on its own. Nothing from the discarded or superseded work is included, and no code: the scripts live with the full project.

## The twelve steps

| Folder | What the step does | Result |
|---|---|---|
| `01_Library` | Build the screening library from ChEMBL | 8,942 molecules, 12,658 protomer entries; 69 actives held out |
| `02_Receptor` | Prepare the receptor and the docking box | Repaired 2OZ5 chain B, Cys160 thiolate, 30 Å box on OMTS |
| `03_Docking_Screen` | Dock the library with Vina, exhaustiveness 8 | 12,772 ligands docked; 8,886 molecules in the catalytic site |
| `04_Benchmark_Known_Actives` | Check the screen against the held-out actives | Actives score better, but weakly once size is accounted for |
| `05_Reference_Filter_And_OMTS_Redock` | Score the co-crystal ligand, keep what beats it | Cut-off −9.93 kcal/mol; 459 molecules pass |
| `06_Consensus_Ex32` | Redock a selected set at exhaustiveness 32, two engines | 663 scored, 483 in site with both; poses reused in step 08 |
| `07_Pool_And_PLIP_Calibration` | Build the 2,004-molecule pool, calibrate PLIP on controls | Only the Arg166/Lys164 salt bridge enriches actives |
| `08_Tiers_Redock_And_Final_Ranking` | Tier, redock, check stability, rescore, rank | **274 pose-stable molecules ranked** |
| `09_Final_Results` | The result lists, collected | The ranked 274, the tiered 2,004, the 459, plus `figures/` with the four compounds' 2D structures and interaction map |
| `10_MD` | 100 ns duplicate MD, 5 systems | All stable; MPB1 the most rigidly held ligand |
| `11_FEP` | Free-energy perturbation, 20 lambda windows | OMTS +22.71, MPB1 +14.31 kcal/mol (ranking only) |
| `12_MMGBSA` | MM-GBSA binding energy over each trajectory | OMTS −53.64, MPB4 −48.88, MPB1 −40.04 kcal/mol |

Each folder has a `STEP_INFO.md` saying what the step did and what its results mean.

## Start here

| | |
|---|---|
| `MptpB_2OZ5_Project_Report.docx` | The full written report: methods, results, discussion, 18 tables, 14 figures |
| `workflow_diagram.png` | The twelve stages of the protocol on one page — Figure 1 of the report |
| `09_Final_Results/Output/final_ranked_stable_molecules.csv` | The 274 ranked molecules — the output of the screen |
| `10_MD/Output/MD_plots_R1_R2/` | Figures 2–10 |
| `11_FEP/Output/FEP_plots/` | Figures 11–12 |
| `12_MMGBSA/Output/MD_MMGBSA_Table.docx` | The MM-GBSA tables |
| `09_Final_Results/Output/figures/` | 2D structures and the PyMOL binding-site renders of the four final compounds |

## The four compounds taken to simulation

| Label | ChEMBL id | Consensus rank |
|---|---|---|
| OMTS | co-crystal ligand of 2OZ5 (residue 7XY) | reference |
| MPB1 | CHEMBL1630914 | 2 |
| MPB2 | CHEMBL5171554 | 8 |
| MPB3 | CHEMBL3291054 | 20 |
| MPB4 | CHEMBL3330934 | 22 |

The MD output folders for MPB1 are named `results_ChemBL630914_*`, which is missing a digit. The compound is **CHEMBL1630914**; the FEP folder and every ranking file use the correct identifier.

## What is deliberately not here

Four folders of the full project are left out because their results are not part of the reported workflow:

- **The discarded first docking run.** Its receptor had a rebuilt loop that blocked the OMTS pocket, and no known active docked in the catalytic site. The whole run was thrown away and repeated with the repaired receptor, which is step 02 here.
- **An earlier shortlist workflow** that produced 52 pose-stable molecules and 8 final candidates: a GNINA rescoring pass, a stereoisomer and protomer expansion, and a PLIP analysis of the 8. It was superseded by the pool-based workflow of steps 07 and 08, whose 274-molecule ranking contains all of those molecules. For the same reason `molecules_refined.csv` is left out of `09_Final_Results`.

Both are preserved in the full project at `../PROJECT_BY_STEP/`, together with every step's inputs, the scripts that produced each result, and the per-step input/output documentation.

## Some bulk data is zipped

Eight archives carry data that is large but compresses well. Unzip each in place to use it.

| Archive | Contents | Unpacked |
|---|---|---|
| `01_Library/Output/final_library_3d_mmff94.sdf.zip` | the 3D library, 12,658 protomer entries | 44 MB |
| `03_Docking_Screen/Input/final_library_3d_mmff94.sdf.zip` | the same library, as docked | 44 MB |
| `06_Consensus_Ex32/Output/vina32_out.zip`, `vinardo32_out.zip` | the exhaustiveness-32 poses | 17 MB each |
| `08_Tiers_Redock_And_Final_Ranking/Input/vina32_out.zip`, `vinardo32_out.zip` | the same poses, as reused | 17 MB each |
| `10_MD/Output/dccm_raw_matrices.zip` | raw DCCM matrices of all ten runs | 79 MB |
| `11_FEP/Output/lambda_dhdl_xvg.zip` | raw dH/dlambda of all five systems | 50 MB |

The `finalenergy.txt` files the FEP numbers come from are left unpacked in each system folder.

## How to read the results

- Docking scores are not binding energies. Vina scores grow with molecule size, so size-corrected scores are reported alongside the raw ones.
- The Cys160 thiolate is a modelling assumption and should be confirmed.
- Redocking OMTS never reproduced the crystal pose within 2 Å, so single-pose accuracy is limited; the ranking is more trustworthy than any individual pose.
- The FEP totals are reported as a ranking. The sign convention of the run is unconfirmed, so the absolute values should not be quoted as binding free energies.
- The final list is a ranked set of candidates for experimental follow-up, not evidence of binding.
