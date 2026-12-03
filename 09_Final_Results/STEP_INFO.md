# 09_Final_Results

**The result lists, collected.**

## Results in this folder

The ranked 274, the 2,004-molecule pool with tiers, the 459 molecules that beat OMTS, and the list naming the 4 compounds taken forward to simulation.

`molecules_refined.csv` (the 52-molecule shortlist and 8 candidates of the superseded workflow) is deliberately not included here.

## figures/

- `compound_2d_structures.png` — the four final compounds, drawn from the protomer forms that were docked and simulated. Figure 12 of the report.
- `plip_interaction_map.png` — which receptor residue each compound contacts and by what kind of interaction, from PLIP on the exhaustiveness-32 poses. Filled markers are contacts seen in both the Vina and the Vinardo pose, open markers in one only. Figure 13 of the report.

Phe161 and Arg166 are the only two residues contacted by all four compounds, and the Arg166 contact is a hydrogen bond in every one. Both lie in the catalytic P-loop.

These are results only. The step's inputs are the results of the step before it, already in this folder tree. In the full project this step is `12_Final_Results`, where its inputs, its scripts and its longer write-up are kept.
