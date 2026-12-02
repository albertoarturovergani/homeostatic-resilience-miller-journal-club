# Homeostatic resilience after synaptic loss

Code accompanying:

Vergani, A. A. *What does homeostasis preserve after synaptic loss?* Biological Cybernetics, Journal Club — **Submitted**.

## Contents

`project_sources_results.zip` contains only simulation and analysis code, dependency requirements and reproduction instructions. No manuscript, LaTeX source or paper PDF is included.

## Reproduction

Extract the archive into a clean directory, then run:

```bash
python -m pip install -r requirements.txt
python scripts/fetch_upstream.py
export OPENBLAS_NUM_THREADS=1
export OMP_NUM_THREADS=1
export MPLCONFIGDIR=/tmp/miller-mpl
python repos/extension/meanfield.py
python repos/extension/validate.py
python repos/extension/original_spiking.py
python repos/extension/run_fullsize.py
python repos/extension/finalize.py
python repos/extension/scaling_control.py
python repos/extension/report_scaling.py
python repos/extension/plot_results.py
```

Full spiking simulations require substantial computation. Generated matrices and outputs are not versioned in this repository. The analysis tests permanent random E-to-E synapse loss with frozen weights, Miller plasticity and idealized global E-to-E endpoint scaling. Input-response recovery is not a measurement of memory or task performance.

## Upstream attribution

Miller MC, Miehl C, Doiron B (2026). Homeostatic Plasticity Enables Stable Yet Tunable Neuronal Assemblies. PRX Life 4:043013. https://doi.org/10.1103/b6tm-8q3d

Original source: https://github.com/MikiMiller95/Homeostatic-Tunable-Assemblies

Pinned commit: e949ae7e976ee0e90a27fb5c1eb487fa40462d88.

The fetch script retrieves the original source directly. No explicit upstream license was found in the downloaded manifest; no relicensing is asserted. No blanket open-source license is assigned to this working code. AI assisted with code implementation and analysis; author verification remains necessary.
