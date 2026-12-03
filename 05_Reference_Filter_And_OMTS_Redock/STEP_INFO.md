# 05_Reference_Filter_And_OMTS_Redock

**Score the co-crystal ligand and keep only molecules that beat it.**

## What this step produced

OMTS sets the cut-off at -9.93 kcal/mol; 459 molecules pass it. `redock_omts/` is the control: redocking OMTS never reproduced the crystal pose within 2 A, which bounds how far single-pose accuracy can be pushed.

`Input/` holds what this step consumed and `Output/` what it produced. Inputs that are an earlier step's output are real copies, so the folder stands on its own; `Input/README.md` says where each file came from. In the full project this step is `05_Reference_Filter_And_OMTS_Redock`, where its inputs, its scripts and its longer write-up are kept.
