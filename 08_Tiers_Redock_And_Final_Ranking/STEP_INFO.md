# 08_Tiers_Redock_And_Final_Ranking

**Tier the pool, redock, check pose stability, rescore and rank.**

## What this step produced

581 molecules survive the tiering and redock; 274 are pose-stable (210 tier 1, 64 tier 2) and are ranked by the mean of the Vina, Vinardo and GNINA z-scores. `final_ranked_stable_molecules.csv` is the result of the screen.

`Input/` holds what this step consumed and `Output/` what it produced. Inputs that are an earlier step's output are real copies, so the folder stands on its own; `Input/README.md` says where each file came from. In the full project this step is `11_Tiers_Redock_And_Final_Ranking`, where its inputs, its scripts and its longer write-up are kept.
