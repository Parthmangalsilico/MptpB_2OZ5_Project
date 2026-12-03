# 07_Pool_And_PLIP_Calibration

**Build the 2,004-molecule pool and calibrate the interaction rules.**

## Results in this folder

PLIP run on 2,418 complexes with known actives and random library molecules as controls. Only the salt bridge to Arg166 or Lys164 enriches actives (33% against 14% random). Heavy-atom count alone gives AUC 0.856 and all PLIP features add 0.020, so PLIP is used to tier molecules, not to discard them.

These are results only. The step's inputs are the results of the step before it, already in this folder tree. In the full project this step is `10_New_Workflow_Pool_And_PLIP_Check`, where its inputs, its scripts and its longer write-up are kept.
