# 05_Reference_Filter_And_OMTS_Redock

**Score the co-crystal ligand and keep only molecules that beat it.**

## Results in this folder

OMTS sets the cut-off at -9.93 kcal/mol; 459 molecules pass it. `redock_omts/` is the control: redocking OMTS never reproduced the crystal pose within 2 A, which bounds how far single-pose accuracy can be pushed.

These are results only. The step's inputs are the results of the step before it, already in this folder tree. In the full project this step is `05_Reference_Filter_And_OMTS_Redock`, where its inputs, its scripts and its longer write-up are kept.
