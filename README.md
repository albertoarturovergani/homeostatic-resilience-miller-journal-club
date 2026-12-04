# Tunable assemblies under virtual neuronal attack

Version 1.0.0: reproducible code for the frozen-weight neuronal-removal benchmark.
This release supersedes the earlier synapse-loss/scaling archive for the current
Biological Cybernetics Journal Club. The manuscript is maintained separately.

## Run from scratch

Extract `project_sources_results.zip` into a clean directory, then run:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-lock.txt
python reproduce.py all --workers 4
```

The script fetches two hash-verified files from Miller's pinned public source,
reconstructs all 60 networks and runs 540 frozen null/probe pairs. It produces
seed-level outputs, bootstrap intervals and the four-panel figure. Protocol,
validation details and separate-stage commands are in the archive's README.

Validation: all 540 recomputed paired assays agree exactly with the original
recorded arrays; the resulting figure is pixel-identical. Twelve reference
tests also pass in a fresh isolated Python environment.

This repository contains only code, configuration, dependency locks and
documentation. Manuscript LaTeX/PDF, cover letter and seed-level outputs are
not uploaded. Supplementary Software S1 is supplied separately to reviewers.
The repository remains private during review. No journal submission is made
by updating this repository.

## Sources

Miller MC, Miehl C, Doiron B (2026), Homeostatic Plasticity Enables Stable Yet
Tunable Neuronal Assemblies, PRX Life 4:043013. https://doi.org/10.1103/b6tm-8q3d

Original code: https://github.com/MikiMiller95/Homeostatic-Tunable-Assemblies

Pinned commit: e949ae7e976ee0e90a27fb5c1eb487fa40462d88.
Upstream code is fetched from the original source; no upstream relicensing or
blanket open-source license is asserted.

Attack-order adaptation: Argiris, Stern & Habeck (2026),
https://doi.org/10.1162/IMAG.a.1065. This is a synaptic-network adaptation, not
a replication of the BOLD-network or clinical analysis.
