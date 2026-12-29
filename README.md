# Odra

**Quantum materials (DFT) simulator built from scratch for NVIDIA GPUs and multi-core CPUs.**

> **Note:** Odra is commercial software. This repository hosts the public landing page, reproducible Quantum ESPRESSO benchmark inputs, and measurement notes, not the solver source code.

Website, demo videos, and capabilities: **[mwajda.com/odra/](https://mwajda.com/odra/)**

## Overview

Odra is a clean-room plane-wave DFT engine that runs unchanged Quantum ESPRESSO (`pw.x`) input files with matching reference energies, forces, stress, and QE-compatible stdout, XML, and `.save` directories (no GPL code). It runs as a standalone binary inside existing `mpirun` / `srun` workflows (`odra -in job.in`) or embeds as a native C/Fortran library (`libodra`).

## Reproducible Benchmarks (vs. Tuned Quantum ESPRESSO 7.6)

- **GPU (`NVIDIA H200`):** `13.4x` faster on 96-atom `Li2O` ab initio molecular dynamics ([input](benchmarks/Li2O_md.in), [measurement notes](benchmarks/HOW-MEASURED.txt)).
- **CPU (`AMD EPYC 9654`, 32 cores):** `5.1x` faster on `FePt` spin-orbit AIMD ([input](benchmarks/FePt_cpu_md.in), [measurement notes](benchmarks/HOW-MEASURED-CPU.txt)).

## Invited Talk

- **January 27, 2027 (ENCCS HPC Webinar):** *GPU-Accelerated DFT for Materials Science on HPC: Faster Quantum ESPRESSO Workflows with Odra* (EuroCC National Competence Centre Sweden).

## Contact & Evaluation

Commercial licensing and 30-day evaluation binaries are available for industrial R&D teams, AI-materials labs, and scientific software platforms.

- Email: `maciej@mwajda.com`
- Site: [mwajda.com](https://mwajda.com)
- LinkedIn: [linkedin.com/in/maciej-marcin-wajda](https://www.linkedin.com/in/maciej-marcin-wajda/)
