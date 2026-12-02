# Homeostatic resilience after synaptic loss

Companion project for the **Biological Cybernetics Journal Club author draft**:
*What does homeostasis preserve after synaptic loss?*

Alberto Arturo Vergani, Department of Brain and Behavioral Sciences, University of Pavia.

## Files

- `project_sources_results.zip`: unpack at the project root for simulation/analysis scripts, seed-level summaries, protocols, figures, LaTeX source and bibliography.
- `journal_club.pdf`: current author draft, not submitted or peer reviewed.
- `requirements.txt`: Python dependencies.

## Main result

Five networks of 500 excitatory and 500 inhibitory neurons undergo permanent random loss of 20% of E-to-E connections. Both Miller plasticity and idealized E-to-E scaling restore the approximately 20-Hz firing target; only scaling approximately restores the measured prelesion input responses.

| Mean measure | Frozen | Miller | Scaling |
|---|---:|---:|---:|
| Firing (Hz) | 14.67 | 19.96 | 19.98 |
| Impulse-response area (% prelesion) | 50.9 | 51.3 | 100.4 |
| External-input gain (% prelesion) | 73.6 | 73.9 | 100.2 |

Scaling is an idealized global endpoint calibration, not a local learning rule or a simulation of biological recovery kinetics. Response probes are deterministic evaluations of learned/frozen matrices; firing is validated in spiking simulations. These results do not demonstrate memory or behavioral recovery. The control is a specific extension of Miller, not a new general principle about homeostasis.

## Reproduction

Unzip the project archive, then install dependencies and retrieve the original sources:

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
python repos/extension/figure_journal_club.py
```

Full spiking simulations require substantial computation. Large weight snapshots are regenerated and excluded from this compact archive. The supplied CSV summaries and draft figures can be inspected without running simulations. Run in a fresh extracted directory; do not combine partial or older output sets. The N=100 exploratory failure is documented and excluded from accepted results.

Compile the manuscript in `drafts/journal_club_v01` with pdflatex, bibtex, pdflatex, pdflatex. The Springer Nature class and bibliography style retain their original notices.

## Attribution and licensing

Original study: Miller MC, Miehl C, Doiron B (2026), *Homeostatic Plasticity Enables Stable Yet Tunable Neuronal Assemblies*, PRX Life 4:043013. https://doi.org/10.1103/b6tm-8q3d

Original repository: https://github.com/MikiMiller95/Homeostatic-Tunable-Assemblies

Pinned commit: `e949ae7e976ee0e90a27fb5c1eb487fa40462d88`.

Original upstream source is not redistributed in this archive: a fetch script retrieves the pinned version directly. No explicit upstream license was found in the downloaded manifest; no relicensing is asserted. Extension code, draft text and analysis remain an author-review work in progress, without a blanket open-source license. Third-party template notices apply to their respective files.

Generative AI assisted with code, analysis, literature discovery and manuscript preparation. Independent author verification is required. Funding, competing interests, Junior Scientists eligibility and a persistent public archive remain to be finalized before submission.
