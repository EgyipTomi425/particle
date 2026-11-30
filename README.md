# particle

### ▶ [Particle Slingshot – play it in your browser](https://epic-slingshot.netlify.app/)

An interactive browser game: fire protons, pions, electrons and muons with a slingshot or a shotgun into a simulated ePIC LFHCal
and watch the showers develop. The showers follow the models and parameters of this project's GEANT4 simulations and
neural-network studies. English and Hungarian; source in [`submodules/epic-slingshot/`](https://github.com/robertlakatos/epic-slingshot).

Particle simulation project.

## Structure

- `articles/` — articles and notes.
- `files/` — project files.
- `src/` — application source code (currently empty).
- `outputs/` — generated simulation outputs (ignored by Git, except for the `.gitkeep` placeholder).
- `submodules/geant4/` — Git submodule referencing [EgyipTomi425/geant4](https://github.com/EgyipTomi425/geant4) on its `master` branch.
- `submodules/Particle_Physics_Visualization/` — Git submodule referencing [martinsandor707/Particle_Physics_Visualization](https://github.com/martinsandor707/Particle_Physics_Visualization) on its `main` branch.
- `submodules/shape-form-particle/` — Git submodule referencing [EgyipTomi425/shape-form-particle](https://github.com/EgyipTomi425/shape-form-particle) on its `master` branch: analytic 3D shower-shape formulas (electron, muon, pion, proton) fitted to the LFHCal simulation, the answers to issue #1 (core, MIP segment and halo of the shower; `results/core_mip/`) and Sofiya's energy-density notebook of issue #2 (`notebooks/11_density.ipynb`).
- `submodules/models-particle/` — Git submodule referencing [EgyipTomi425/models-particle](https://github.com/EgyipTomi425/models-particle) on its `master` branch: calorimeter neural-network models (segmentation, incidence angle, momentum).
- `submodules/Echter_XGBoost/` — Git submodule referencing [EgyipTomi425/Echter_XGBoost](https://github.com/EgyipTomi425/Echter_XGBoost) on its `main` branch: GPU inference for XGBoost regression models in C++20 (CUDA, cuDF).
- `submodules/epic-slingshot/` — Git submodule referencing [robertlakatos/epic-slingshot](https://github.com/robertlakatos/epic-slingshot) on its `main` branch: interactive particle/physics slingshot simulation ([live demo](https://epic-slingshot.netlify.app/)).

## Clone

```sh
git clone --recurse-submodules https://github.com/EgyipTomi425/particle.git
```

## Update submodules

```sh
git submodule update --remote
git add submodules/geant4 submodules/Particle_Physics_Visualization submodules/shape-form-particle submodules/models-particle submodules/Echter_XGBoost submodules/epic-slingshot
git commit -m "Update submodules"
```

The `particle` repository uses `master`. Each submodule tracks its own configured branch.
