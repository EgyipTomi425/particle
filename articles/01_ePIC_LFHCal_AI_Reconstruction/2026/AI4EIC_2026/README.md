# AI4EIC 2026: AI-enhanced readout and real-time calorimeter reconstruction for the EIC

[![AI4EIC
2026](https://img.shields.io/badge/AI4EIC_2026-Duke_University,_16_Dec_2026-0b5394)](https://indico.bnl.gov/event/33532/contributions/133400/)
[![talk
recording](https://img.shields.io/badge/talk-recording_%28MP4,_19_min%29-c0392b)](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/AI4EIC_2026_talk_recording_2026-12-16.mp4)
[![slides](https://img.shields.io/badge/slides-PPTX-d35400)](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/CalorimeterAIDukeNovitzky_v6.pptx)
[![release](https://img.shields.io/badge/release-v4__2026__12-2e7d32?logo=github)](https://github.com/EgyipTomi425/models-particle/releases/tag/v4_2026_12)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.10-ee4c2c?logo=pytorch&logoColor=white)](https://github.com/EgyipTomi425/models-particle/blob/v4_2026_12/requirements.txt)

**Release:** the material of this talk is the release
[`v4_2026_12`](https://github.com/EgyipTomi425/models-particle/releases/tag/v4_2026_12) of
[models-particle](https://github.com/EgyipTomi425/models-particle): the recording of the talk, the slides, and what was
added for the talk (the networks on the calibrated energy sum, the estimators side by side, where the networks look, the
exact 13-channel oracle optimum, inference speed). It uses the networks of
[`v3_2026_12`](https://github.com/EgyipTomi425/models-particle/releases/tag/v3_2026_12) (four longitudinal readouts on
the 2M datasets, x–y networks trained from scratch), which build on the readout study of
[`v2_2026_12`](https://github.com/EgyipTomi425/models-particle/releases/tag/v2_2026_12) (issue
[#3](https://github.com/EgyipTomi425/particle/issues/3)).

## Files

All links point to release assets or to the tagged version of the code.

| file | content |
|---|---|
| [`AI4EIC_2026_talk_recording_2026-12-16.mp4`](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/AI4EIC_2026_talk_recording_2026-12-16.mp4) | the recording of the talk (19 min, 1920 × 1080, 93 MiB; audio −23 LUFS, mono) |
| [`CalorimeterAIDukeNovitzky_v6.pptx`](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/CalorimeterAIDukeNovitzky_v6.pptx) | the slides, our final version (43 slides with speaker notes) |
| [`CalorimeterAIDukeNovitzky_v6_animated.pptx`](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/CalorimeterAIDukeNovitzky_v6_animated.pptx) | the same slides with animations |
| [`methods_test.png`](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/methods_test.png) | the estimators side by side per 5 GeV/c (shown below) |
| [`speed_methods.png`](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/speed_methods.png) | the inference speed of all 36 networks, three ways (shown below) |
| [`figures_v4.zip`](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/figures_v4.zip), [`tables_v4.zip`](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/tables_v4.zip) | the figures and tables added for the talk |
| [`results_v4_per_event.zip`](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/results_v4_per_event.zip) | per-shower outputs of the trees with the shower position |
| [`SHA256SUMS.txt`](https://github.com/EgyipTomi425/models-particle/releases/download/v4_2026_12/SHA256SUMS.txt) | checksums of the assets |
| [`lib/readout/README.md`](https://github.com/EgyipTomi425/models-particle/blob/v4_2026_12/lib/readout/README.md) ([magyarul](https://github.com/EgyipTomi425/models-particle/blob/v4_2026_12/lib/readout/README.hu.md)) | the full description, all numbers and the commands to reproduce them |
| [`lib/readout/results/v3/figures/`](https://github.com/EgyipTomi425/models-particle/tree/v4_2026_12/lib/readout/results/v3/figures) | all figures of v3 and v4 |

The PDF on the [contribution page](https://indico.bnl.gov/event/33532/contributions/133400/) is the speaker's version of
the slides (v7final: the same slides in a different order, many of them in the backup); the v6 decks above are our final
version, with the final measured numbers.

## The conference

**AI4EIC 2026**, "Artificial Intelligence for the Electron Ion Collider", the 5th workshop of the AI4EIC series, was
held at Duke University (Love Auditorium, Durham, NC) on 15–18 December 2026, in person with live streaming
([Indico](https://indico.bnl.gov/event/33532/)). The series covers AI and machine learning for the whole EIC, from
accelerator and detector design to theory and analysis; this edition focused on ongoing work for the ePIC experiment and
beyond (calibration, monitoring, experimental control, data analysis, distributed ML). Its scientific organizing
committee comes from BNL, Jefferson Lab, MIT, Stanford, INFN, Duke, William & Mary, the Catholic University of America
and Stony Brook; the proceedings will be published in JINST.

Our contribution: **"AI-Enhanced Readout and Real-Time Calorimeter Reconstruction for the EIC"**, session "Calibration,
Monitoring, and Experimental Control in Streaming Environments", 16 December 2026, 11:50 EST (17:50 CET), speaker N.
Novitzky (ORNL).

## What the talk is about

The talk has four parts (slide 2):

1. **The challenge.** ePIC reads out every hit without a trigger: O(10 Tbps) come in, and about 100× has to be removed
   online. The forward hadronic calorimeter LFHCal has 60 steel–scintillator layers with a SiPM on every tile (525,120
   SiPMs), but only 108 readout channels per 8-tower module (480 SiPMs), so the 60 layers of a tower are summed into 13
   channels.
2. **AI reconstruction.** Momentum (energy), position and polar angle of single showers, from the energy sum through
   shower-shape formulas and boosted trees to neural networks, and how fast the networks run.
3. **Two nearby showers.** Separating two overlapping showers cell by cell, and choosing the 13 readout channels out of
   the 60 layers so that they stay separable.
4. **AI in the readout chain.** A look-up table in the gRDO instead of pulse fitting, clustering on GPUs at the FELIX
   servers, and calibration with LED pulses in the abort gap.

The simulation: Geant4 showers with only the LFHCal and no magnetic field, 2M protons, 2M pions and 2M electrons
(0–80 GeV/c). The networks are x–y networks, one architecture for all tasks: 3×3 convolutions on the tower lattice
within each readout channel, one token per (event, channel) slice, a transformer along the depth; for segmentation a
depth attention per tower and two slots that split the cells between the two showers.

## Results

### Every step helps, the network most

σ68 of p̂/p − 1 on all test showers (300,000 per species); with every readout the network's σ68 is 34–41 % below that of
the trees for hadrons and 16–25 % for electrons.

| momentum σ68 | proton | pion | electron |
|---|---|---|---|
| energy sum (calibrated) | 19.39 % | 19.05 % | 7.90 % |
| energy sum + formula (hw#1) | 13.15 % | 14.37 % | 7.00 % |
| boosted trees, hw#1 profile | 13.13 % | 13.55 % | 6.04 % |
| network, hw#1 (13 channels) | 8.36 % | 8.71 % | 4.84 % |
| network, 60 layers | 7.68 % | 8.10 % | 4.41 % |

![the estimators per 5 GeV/c](https://raw.githubusercontent.com/EgyipTomi425/models-particle/v4_2026_12/lib/readout/results/v3/figures/methods_test.png)

The same estimators per 5 GeV/c. The polar angle (no trees) improves in the same steps; pion: 3.448 mrad from the energy
centre, 2.053 mrad with the formula, 1.025 mrad with the hw#1 network and 0.861 mrad with the 60-layer network.

### What fewer channels cost

Loss against the 60 layers on the locked test showers and pairs, the range over proton, pion and electron (segmentation:
MAE_w60, the energy-weighted error of the A share on the 60-layer cells; momentum and angle: σ68):

| | hw#1, 13 channels (2/3/8 layers) | ePIC 7 | 5/10/15 (7 channels) |
|---|---|---|---|
| segmentation | +4.2–6.4 % | +10.7–28.8 % | +8.9–27.9 % |
| momentum | +7.5–9.6 % | +10.2–21.4 % | +12.0–20.3 % |
| polar angle | +8.1–19.0 % | +30.2–35.0 % | +27.7–32.9 % |

The ranking is the same for all species and tasks: 60 layers < hw#1 < the 7-channel readouts. The 13-channel hardware
layout hw#1 (3 2 2 2 2 3 3 3 8 8 8 8 8 layers, the oracle optimum with summers of 2, 3 or 8 layers) is close to the
exact optimum of all 1.1 × 10¹² ways to cut 60 layers into 13 channels: the oracle's mixing measure η is 0.242 against
0.218 (near uniform 0.298, ePIC 7 0.453; pion test pairs).

### Fast enough: 2–15 µs per shower on one H200

Timed on one H200 from the hit cells in GPU memory to the network output (token building, neighbour search, network), in
BF16, with four inference changes and `torch.compile`; the accuracy stays the same (σ68 within 0.02 percentage points
for momentum and 0.004 mrad for the angle).

| one H200, µs per prediction | 60 layers | hw#1 (13) | ePIC 7 |
|---|---|---|---|
| pion momentum, one shower | 13.0 | 7.0 | 5.6 |
| pion segmentation, one pair | 111 | 69.1 | 58.7 |
| faster than the v3 code (momentum / segmentation) | 6.5× / 3.7× | 6.4× / 3.2× | 6.3× / 3.2× |

- All 36 networks (3 species × 3 tasks × 4 readouts): 2–15 µs per shower for momentum and angle, 25–123 µs per pair for
  the segmentation; 5.4–6.5× and 3.1–6.2× faster than the v3 code.
- The work is memory-bound (pion momentum network, v3 code): gathers and element-wise steps take most of the GPU time,
  the matrix products only 6 %; by step, the x–y convolutions take 80–81 % of the time and the z transformer 2–3 %.
- The segmentation was the slow one: its depth attention padded every tower to all channels, and with 60 layers only
  10–11 % of those places hold a hit. Over the occupied channels only, the compiled 60-layer segmentation network is
  1.52–1.74× faster with the same accuracy.
- C++ (AOTInductor) and TensorRT 10 give the same accuracy but are slower than `torch.compile`.

![predictions per second, three ways](https://raw.githubusercontent.com/EgyipTomi425/models-particle/v4_2026_12/lib/readout/results/v3/figures/speed_methods.png)

All 36 networks, fastest version (the changes and `torch.compile`, BF16): showers (pairs) per second, time per shower
(pair), and the factor against the v3 code (batch 512 / 64):

| | 60 layers | 13 (hw#1) | 7 (ePIC 7) | 7 (5/10/15) |
|---|---|---|---|---|
| proton, momentum | 68,839 (14.5 µs, 6.5×) | 126,013 (7.9 µs, 6.5×) | 159,693 (6.3 µs, 6.3×) | 156,262 (6.4 µs, 6.3×) |
| proton, angle | 68,826 (14.5 µs, 6.5×) | 125,979 (7.9 µs, 6.5×) | 160,103 (6.2 µs, 6.3×) | 156,117 (6.4 µs, 6.3×) |
| proton, segmentation (pair) | 8,100 (123 µs, 3.7×) | 13,064 (76.5 µs, 3.2×) | 15,542 (64.3 µs, 3.1×) | 15,278 (65.5 µs, 3.1×) |
| pion, momentum | 76,722 (13.0 µs, 6.5×) | 141,996 (7.0 µs, 6.4×) | 178,750 (5.6 µs, 6.3×) | 175,031 (5.7 µs, 6.3×) |
| pion, angle | 76,931 (13.0 µs, 6.5×) | 142,083 (7.0 µs, 6.4×) | 179,051 (5.6 µs, 6.3×) | 175,597 (5.7 µs, 6.3×) |
| pion, segmentation (pair) | 9,033 (111 µs, 3.7×) | 14,473 (69.1 µs, 3.2×) | 17,036 (58.7 µs, 3.2×) | 16,797 (59.5 µs, 3.2×) |
| electron, momentum | 233,010 (4.3 µs, 5.4×) | 376,467 (2.7 µs, 5.5×) | 474,198 (2.1 µs, 6.1×) | 451,186 (2.2 µs, 6.0×) |
| electron, angle | 233,783 (4.3 µs, 5.4×) | 374,218 (2.7 µs, 5.5×) | 477,607 (2.1 µs, 6.1×) | 456,304 (2.2 µs, 5.7×) |
| electron, segmentation (pair) | 30,663 (32.6 µs, 4.7×) | 36,224 (27.6 µs, 5.9×) | 38,142 (26.2 µs, 6.2×) | 39,523 (25.3 µs, 6.2×) |

Where the GPU time goes in the momentum network: the share of each step, pion, batches of 2,048 showers, without
`torch.compile`; the v3 code with 60 layers, hw#1 and ePIC 7, and the 60-layer network with the code changes
([`v3_stage_time.py`](https://github.com/EgyipTomi425/models-particle/blob/v4_2026_12/lib/scripts/v3_stage_time.py),
[`stage_time_pion.json`](https://github.com/EgyipTomi425/models-particle/blob/v4_2026_12/lib/readout/results/v3/stage_time_pion.json)):

| step | 60 layers | 13 (hw#1) | 7 (ePIC 7) | 60 layers, with the changes |
|---|---|---|---|---|
| x–y convolutions (3 blocks) | 79.7 % | 81.3 % | 80.8 % | 71.3 % |
| slice tokens: pooling, slice sums | 8.4 % | 8.0 % | 8.1 % | 12.2 % |
| cell-token MLP | 4.4 % | 4.5 % | 4.6 % | 6.4 % |
| neighbour search | 3.2 % | 2.2 % | 2.0 % | 3.9 % |
| z transformer (4 layers) | 2.9 % | 1.7 % | 1.8 % | 4.2 % |
| token building from cells | 1.4 % | 2.1 % | 2.6 % | 1.9 % |
| head | 0.0 % | 0.1 % | 0.1 % | 0.0 % |
| total per shower: v3 code → with the changes | 80.1 → 55.1 µs | 41.6 → 28.8 µs | 31.6 → 22.7 µs | 55.1 µs |

Where the GPU time goes in the segmentation network: GPU time per step with the code changes, without `torch.compile`,
batches of 256 pion pairs; "padded": the depth attention padded to all channels of the readout, as in the v3 code
([`v3_seg_time.py`](https://github.com/EgyipTomi425/models-particle/blob/v4_2026_12/lib/scripts/v3_seg_time.py),
[`seg_time_pion.json`](https://github.com/EgyipTomi425/models-particle/blob/v4_2026_12/lib/readout/results/v3/seg_time_pion.json)):

| step, µs per pair | 60 layers | 13 (hw#1) | 7 (ePIC 7) | 7 (5/10/15) |
|---|---|---|---|---|
| x–y convolutions (3 blocks) | 74.3 | 38.0 | 28.5 | 29.3 |
| two slots (3 rounds of attention) | 50.2 | 26.0 | 19.5 | 20.1 |
| depth attention per tower | 47.8 (padded: 107.4) | 32.2 (padded: 46.7) | 28.1 (padded: 37.9) | 28.4 (padded: 38.1) |
| 4th x–y block | 24.7 | 12.7 | 9.5 | 9.8 |
| the rest: slice pooling and sums, indexing | 18.7 | 10.1 | 7.8 | 8.0 |
| token building (the pair's cells merged) | 7.4 | 6.9 | 7.1 | 7.1 |
| back to the cells (MLP) | 7.4 | 3.8 | 2.9 | 2.9 |
| cell-token MLP | 6.9 | 3.9 | 3.1 | 3.1 |
| neighbour search | 4.7 | 3.0 | 2.5 | 2.6 |
| z transformer (4 layers) | 3.3 | 1.8 | 1.6 | 1.6 |
| total | 245.4 (padded: 305.6) | 138.4 (padded: 153.7) | 110.4 (padded: 122.0) | 112.9 (padded: 123.8) |
| hit cells per pair (one shower) | 2,481 (1,331) | 1,250 (702) | 923 (530) | 950 (545) |
| padded depth attention: places with a cell | 11.0 % | 25.5 % | 35.0 % | 36.0 % |

How it was measured, and all numbers:
[README, Inference speed](https://github.com/EgyipTomi425/models-particle/blob/v4_2026_12/lib/readout/README.md#inference-speed-what-limits-it-and-how-fast-it-gets) at `v4_2026_12`.

### Also in the talk

From the slides (the numbers are those of the slides; the sources are linked):
- Shower shapes: an empirical formula extended by symbolic regression, each new term a physical process, recovers
  76–97 % of the network's gain with 6–38× fewer parameters ([shape-form-particle
  `v2_2026_12`](https://github.com/EgyipTomi425/shape-form-particle/tree/v2_2026_12)).
- Boosted trees on the GPU: [Echter_XGBoost
  `v1_2026_11`](https://github.com/EgyipTomi425/Echter_XGBoost/tree/v1_2026_11) predicts 84.6 M rows per second on one
  H200 (about 12 ns per shower), bit-identical to XGBoost's GPU predictor and 2.5–2.9× faster than the XGBoost C API.
- Two showers sharing a tower (v2, 15,000 proton test pairs,
  [`v2_2026_12`](https://github.com/EgyipTomi425/models-particle/releases/tag/v2_2026_12)): the shower-energy error
  falls from 21.4 % (the old 3D network) to 4.3 % (the x–y network, hw#1).
- Two pions 200–500 mm apart: data-driven channel summing lowers the penalty against a single pion from +60 %
  (traditional summing) to +47 %.
- The readout chain: a look-up table in the gRDO (waveform → maximum and time, about 3.5× fewer bits) and clustering on
  the GPU at the FELIX server give about 620× less data per pion shower; the calibration uses LED pulses in the abort
  gap.

## More

- The full description with all numbers, figures and commands:
  [`lib/readout/README.md`](https://github.com/EgyipTomi425/models-particle/blob/v4_2026_12/lib/readout/README.md) at
  `v4_2026_12` (the v4 section for the talk, the v3 section for the networks and readouts).
- The releases: [`v4_2026_12`](https://github.com/EgyipTomi425/models-particle/releases/tag/v4_2026_12),
  [`v3_2026_12`](https://github.com/EgyipTomi425/models-particle/releases/tag/v3_2026_12),
  [`v2_2026_12`](https://github.com/EgyipTomi425/models-particle/releases/tag/v2_2026_12).
- The discussion: issue [#6](https://github.com/EgyipTomi425/particle/issues/6) (the conference material) and
  [#3](https://github.com/EgyipTomi425/particle/issues/3) (the readout study).
- The shower-shape formulas: [shape-form-particle
  `v2_2026_12`](https://github.com/EgyipTomi425/shape-form-particle/tree/v2_2026_12); the GPU tree inference:
  [Echter_XGBoost `v1_2026_11`](https://github.com/EgyipTomi425/Echter_XGBoost/tree/v1_2026_11).
