# particle

[![Particle Slingshot](https://img.shields.io/badge/play-Particle_Slingshot-00a8a8?logo=netlify&logoColor=white)](https://epic-slingshot.netlify.app/)
[![AI4EIC 2026 talk](https://img.shields.io/badge/AI4EIC_2026-talk_recording-c0392b)](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/AI4EIC_2026_talk_recording_2026-12-16.mp4)
[![models-particle release](https://img.shields.io/github/v/release/EgyipTomi425/models-particle?label=models-particle&color=2e7d32)](https://github.com/EgyipTomi425/models-particle/releases/latest)
[![open issues](https://img.shields.io/github/issues/EgyipTomi425/particle?color=1f6feb)](https://github.com/EgyipTomi425/particle/issues)

### ▶ [Particle Slingshot – play it in your browser](https://epic-slingshot.netlify.app/)

An interactive browser game: fire protons, pions, electrons and muons with a slingshot or a shotgun into a simulated ePIC LFHCal
and watch the showers develop. The showers follow the models and parameters of this project's GEANT4 simulations and
neural-network studies. English and Hungarian; source in [`submodules/epic-slingshot/`](https://github.com/robertlakatos/epic-slingshot).

### ▶ [AI4EIC 2026 talk – watch the recording](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/AI4EIC_2026_talk_recording_2026-12-16.mp4)

*AI-Enhanced Readout and Real-Time Calorimeter Reconstruction for the EIC*: the LFHCal work of this project at the 5th
AI4EIC workshop (Duke University, 15–18 December 2026), talk on 16 December. The final material is the release
[`v4_2026_12`](https://github.com/EgyipTomi425/models-particle/releases/tag/v4_2026_12) of models-particle: the recording, the [slides](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/CalorimeterAIDukeNovitzky_v6.pptx), figures and tables.
Overview, results and all links: [`articles/01_ePIC_LFHCal_AI_Reconstruction/2026/AI4EIC_2026/`](articles/01_ePIC_LFHCal_AI_Reconstruction/2026/AI4EIC_2026/README.md).

Particle simulation project.

## Structure

- `articles/` — articles, talks and notes, by research line and year; for example [`articles/01_ePIC_LFHCal_AI_Reconstruction/2026/AI4EIC_2026/`](articles/01_ePIC_LFHCal_AI_Reconstruction/2026/AI4EIC_2026/README.md), the AI4EIC 2026 talk.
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
