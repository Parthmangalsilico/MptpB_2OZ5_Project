# 09_Final_Results

**The result lists, collected.**

## What this step produced

The ranked 274, the 2,004-molecule pool with tiers, the 459 molecules that beat OMTS, and the list naming the 4 compounds taken forward to simulation.

`molecules_refined.csv` (the 52-molecule shortlist and 8 candidates of the superseded workflow) is deliberately not included here.

## Output/figures/

- `compound_2d_structures.png` — the four final compounds, drawn from the protomer forms that were docked and simulated. **Figure 13** of the report.
- `plip_binding_site_images.png` — each compound in the catalytic site in its exhaustiveness-32 Vina pose, rendered in PyMOL, with every PLIP interaction drawn as a dashed line between the atoms it was measured on. **Figure 14** of the report.
- `plip_site_MPB1_vina.png` … `plip_site_MPB4_vina.png` — the same four renders as separate full-resolution panels.
- `plip_interaction_map.png` — a supplementary summary: all four compounds against every residue they touch, on one axis. Not in the report.

Phe161 and Arg166 are the only two residues contacted by all four compounds, and the Arg166 contact is a hydrogen bond in every one. Both lie in the catalytic P-loop.

`Input/` holds what this step consumed and `Output/` what it produced. Inputs that are an earlier step's output are real copies, so the folder stands on its own; `Input/README.md` says where each file came from. In the full project this step is `12_Final_Results`, where its inputs, its scripts and its longer write-up are kept.
