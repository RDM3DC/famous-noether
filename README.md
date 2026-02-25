# Noether's Theorem

*Conserved current from Phase-Lift symmetry*

**ID:** `famous-noether`  
**Tier:** famous  
**Units:** OK  
**Theory:** PASS  

## Equation

$$
\partial_\mu j^\mu_{PL}=0,\quad j^\mu_{PL}=\frac{\partial\mathcal L_{PL}}{\partial(\partial_\mu\theta_R)}\,\delta\theta_R+\frac{\partial\mathcal L_{PL}}{\partial(\partial_\mu\pi_a)}\,\delta\pi_a
$$

## Description

Noether's theorem applied to the Phase-Lift Lagrangian: continuous symmetries of L_PL yield conserved currents j^μ_PL. The lifted phase θ_R and adaptive period π_a each contribute to the conserved current when the action is invariant under their transformations.

## Assumptions

- The Phase-Lift action admits the continuous symmetry in question.
- Fields are on-shell (equations of motion satisfied).
- Boundary terms vanish in the variational derivation.

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*

## Contributing

You can add images, derivations, simulations, data, or notes to this repo:

| Folder | What goes here |
|--------|---------------|
| `images/` | Plots, diagrams, phase portraits, animations (.png, .jpg, .mp4, ...) |
| `derivations/` | Step-by-step derivations and proofs (.tex, .md, .pdf) |
| `simulations/` | Computational models and code (.py, .ipynb, .jl, .m) |
| `data/` | Numerical results, experimental measurements (.csv, .hdf5, .npy) |
| `notes/` | Research notes, lit reviews, references (.md, .bib, .txt) |
| `docs/` | Formal documents, validation plans (.md, .pdf) |

**Three ways to contribute:**
1. **GitHub Issue** — click [New Issue](../../issues/new?template=artifact_submission.yml) and attach your file
2. **Pull Request** — fork, add files, open a PR
3. **CLI** — `python tools/push_to_equation_repo.py --equation-id famous-noether --file <path> --folder <folder>`

All submissions are content-moderated. See the [full contributing guide](https://github.com/RDM3DC/TopEquations/blob/main/CONTRIBUTING.md).
