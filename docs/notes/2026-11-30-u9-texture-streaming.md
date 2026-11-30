# U-9: texture streaming — what pops in during play (RTX 4070)

WIP (claim). Measuring how textures stream in while the camera moves, on an RTX 4070,
to fill in this note. Nothing measured yet.

## Setup (to be filled)

- Card: NVIDIA GeForce RTX 4070. CPU: AMD Ryzen 5 7600X. Driver: tbd. OS: Windows 11 x64.
- Build: diagnostics (`cargo build --profile diag -p leonida --features diagnostics`).
- Shader cache warmed first, so first-use shader translation does not confound the signal.
- Scene and resolution: tbd.

## Method

`scripts/measure-run.ps1` for an unattended run, then compare the frame-shots of the same
scene a few seconds apart (`world-600` vs `world-1000`) and write down, in words, what
pops in: black, blurry or late textures while the camera moves.

## Findings

To be measured. Figures and words only; no shots or logs leave the machine (asset policy).
