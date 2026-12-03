# 12_MMGBSA

**End-point binding free energy of each simulated complex, by MM-GBSA over the production trajectory.**

## What this step produced

`MD_MMGBSA_Table.docx` is the result: Table 1 gives the full energy decomposition for each of the ten runs, Table 2 the mean of the two replicates per compound with the spread between them.

Mean ΔG_bind over the two replicates, in kcal/mol:

| Compound | ChEMBL id | ΔG_bind | Spread between rounds |
|---|---|---|---|
| OMTS | co-crystal ligand | −53.64 | 4.10 |
| MPB4 | CHEMBL3330934 | −48.88 | 15.80 |
| MPB1 | CHEMBL1630914 | −40.04 | 0.82 |
| MPB2 | CHEMBL5171554 | −33.79 | 2.12 |
| MPB3 | CHEMBL3291054 | −33.61 | 0.85 |

No candidate reaches the co-crystal ligand. MPB4 ranks highest of the four, but its two replicates disagree by 15.8 kcal/mol — far more than any other system — so its position is not yet reliable. MPB1 and MPB3 are the most reproducible, agreeing to under 1 kcal/mol across independent 100 ns runs.

## Files

- `FINAL_RESULTS_MMPBSA_<tag>_<round>.dat` — the gmx_MMPBSA report for one run: the Complex, Receptor, Ligand and Delta blocks with every energy term.
- `FINAL_RESULTS_MMPBSA_<tag>_<round>.csv` — the same run frame by frame, for plotting or re-averaging.
- `MD_MMGBSA_Table.docx` — the two tables.

The tag `ChemBL630914` is MPB1, **CHEMBL1630914**; the simulation folder name is missing a digit.

## Method

Generalized Born, ESURF from LCPO surface areas, 298.15 K, 2,000 complex frames per run, receptor mask `:1-276` and ligand mask `:277`. Those settings are identical across all ten runs, but the gmx_MMPBSA version is not — the runs were split across two machines, the same split as the simulations themselves:

| gmx_MMPBSA | Wraps | Runs |
|---|---|---|
| 1.6.3 | MMPBSA.py v16.0 | MPB4 R1, MPB4 R2 |
| 1.6.5 | MMPBSA.py v16.0 | MPB1 R1, MPB1 R2, MPB3 R1 |
| 1.7.1 | MMPBSA.py v14.0, AmberTools 24.8, GROMACS 2024.3 | OMTS R1, OMTS R2, MPB2 R1, MPB2 R2, MPB3 R2 |

Each `.dat` file records its own version on line 3, so the table above can be checked against the data.

## How to read it

ΔG_bind here is an MM-GBSA interaction energy, not an absolute binding free energy. It has no entropy term and no explicit solvent, so the numbers are far more negative than any real binding free energy and must not be compared with experimental values. They are useful for ranking the compounds against each other and against OMTS, with the caveat above that the ten runs did not all use the same gmx_MMPBSA version. MPB3 is the only compound whose two replicates were processed by different versions, and they agree to 0.85 kcal/mol, which argues the version difference is small against the replicate-to-replicate spread.

These are results only. The input is the trajectories of step `10_MD`. The script that built the tables is `make_mmgbsa_table.py` in the full project at `../../PROJECT_BY_STEP/`.
