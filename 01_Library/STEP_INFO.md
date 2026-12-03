# 01_Library

**Build the screening library from ChEMBL.**

## What this step produced

32,899 ChEMBL molecules filtered to 8,942 molecules (12,658 protomer entries), built in 3D with MMFF94. 69 known actives were held out as a blind test set.

## The filters and their thresholds

| Step | Threshold applied | In | Out |
|---|---|---|---|
| ChEMBL export | three exports, 60,893 activity records (60,488 antimycobacterial, 298 phosphatase inhibitors, 107 MptpB actives) | — | 32,899 |
| Standardisation | largest organic fragment; elements limited to H, C, N, O, F, P, S, Cl, Br, I; neutral parent; canonical tautomer; InChIKey de-duplication | 32,899 | 32,579 |
| Benchmark hold-out | the 69 known MptpB actives moved to a separate control set | 32,579 | 32,510 |
| Lipinski and Veber, TPSA, PAINS | at most 1 violation among MW ≤ 500, cLogP ≤ 5, HBD ≤ 5, HBA ≤ 10, rotatable bonds ≤ 10; TPSA ≤ 160 Å²; no match in PAINS catalogues A, B or C | 32,510 | 25,158 |
| Brenk structural alerts | no Brenk alert except five exemptions: O–N single bond, phosphorus, both sulfonic acid alerts, hydroxamic acid | 25,158 | 13,218 |
| ADMET hard cuts | ADMET-AI human intestinal absorption ≥ 0.20 **and** hERG ≤ 0.70 | 13,218 | 8,942 |
| Protonation | Dimorphite-DL at pH 7.4 ± 0.5 (6.9–7.9), at most 3 charge forms per molecule | 8,942 | 12,658 entries |
| 3D generation | RDKit embedding then MMFF94 minimisation | 12,658 | 12,657 entries |

The three 2D filters were applied together, so 25,158 is their combined effect. Taken one at a time against the 32,510-molecule pool they reject 4,009 (more than one Lipinski/Veber violation), 1,464 (TPSA > 160 Å²), 3,320 (PAINS) and 17,670 (Brenk).

**Why Brenk was relaxed.** Applied strictly it removes 57 of the 69 known actives — it rejects the anionic phosphate-mimic head groups that MptpB actually binds. The five exempted alerts all mark such groups. With the exemptions the stage keeps 13,218 instead of 12,721.

DILI and P-glycoprotein were predicted at the same 0.70 threshold but recorded as flags only, not used as cut-offs: of the 8,942, 7,247 carry a DILI flag, 1,831 a P-gp efflux flag and 1,656 are clear of both. The exact counts are in `Output/library_log.json` and `Output/final_library_log.json`.

`Input/` holds what this step consumed and `Output/` what it produced. Inputs that are an earlier step's output are real copies, so the folder stands on its own; `Input/README.md` says where each file came from. In the full project this step is `01_Library`, where its inputs, its scripts and its longer write-up are kept.
