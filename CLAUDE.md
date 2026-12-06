# CLAUDE.md

Companion code for Korotkine, Cohen, Forbes, "Globally Optimal Data-Association-Free
Landmark-Based Localization Using Semidefinite Relaxations" (IEEE RA-L 2025,
arXiv 2504.08547). Planar (SE(2)) landmark-based localization with *unknown* data
association is written as a QCQP with boolean association variables, lifted, and relaxed
to an SDP; when the relaxation is tight (rank-2 moment matrix, eigenvalue-ratio test) the
solution is certifiably globally optimal. It is compared against max-mixture
Gauss-Newton (navlie) initialised at dead reckoning / ground truth.

## Layout
- `certifiable_uda_loc/certifiable_uda_loc/` - project package
  - `generate_se2_cases.py` - simulated factor graphs; `lost_in_the_woods/` - aer1513 dataset to factor graphs
  - `lifting.py`, `lifted_factor_graph.py`, `constraints/`, `redundant_constraints/` - lifted QCQP and constraints
  - `utias_framework.py` - `UnknownAssociationLocalizationProblem.solve_sdp` (calls `cert_tools.solve_sdp_mosek`)
  - `trials.py` - `MonteCarloResultSdp.postprocess` (unlifting, eigenvalue ratio, costs)
  - `run_monte_carlo.py` - `main_monte_carlo` (SDP + max-mixture baselines per factor graph)
  - `analysis_machinery.py` - `Analysis` grids (`analysis_coarse`, `analysis_fine` = paper); tightness = log10 eig ratio > 5
  - `path_configuration.py` - hard-coded author path (`project_root_dir`), must be edited
  - `tests/` - run by `scripts/0_tests.py`
- `scripts/` - `0_tests.py`, `1_analysis_simulation.py`, `2_analysis_lost_in_the_woods.py`, `3_plot_specific_case.py` (Fig. 1 from `example_result/`), `4_run_specific_case.py`
- `example_result/mc_result_comparison_4.pkl` - bundled MOSEK result of the Fig. 1 LIW case (5 poses, 3 landmarks)
- `poly_matrix/` (vendored), submodules (empty in checkout): `navlie`, `pyfactorgraph`, `pylgmath`, `constraint_learning`, `certifiable-tools`, `aer1513` (dataset .mat files)

## Build / run (native)
Python 3.9+ (README says 3.8.10, but certifiable-tools at the pinned commit uses `list[...]` annotations), `libsuitesparse-dev`,
`pip install -r requirements.txt`, `git submodule update --init` (constraint_learning URL is SSH), `pip install -e` each
submodule and `./certifiable_uda_loc`, then edit `path_configuration.py`. Solver: MOSEK (license needed).

## Docker (replication)
- `Dockerfile` (python:3.9-slim-bookworm, CPU only). Clones submodules over HTTPS at the pinned commits,
  except two stale pins: certifiable-tools -> 2eec9d1 (qol-additions head; pinned one lacks `info["dual_cost"]`)
  and navlie -> 3a82c3b (pinned one lacks `plot_poses(kwargs_line=)`),
  rewrites `project_root_dir` in the image copy, bumps chompack 2.3.3 -> 2.3.4 (no cp39 wheel).
- **No MOSEK license is used.** `docker/open_sdp.py` solves the same dual SDP with CVXPY + Clarabel
  (`DEMO_SOLVER=scs` for SCS). `docker/osrr_open_sdp.pth` (installed in site-packages, active when
  `OSRR_OPEN_SDP=1`, the image default) patches `cert_tools.sdp_solvers.solve_sdp_mosek` right after import,
  so the upstream code (`solver="mosek"`) runs unchanged, also in joblib workers.
- `docker/run_demo.sh` (default CMD): `scripts/0_tests.py`, then `docker/demo.py`:
  re-solves the bundled `example_result` LIW case and compares with the MOSEK result, and runs a small
  simulated grid (3 poses, 2 landmarks, 2x2 noise levels, `DEMO_TRIALS` per config) with the paper's metrics.
  Ends with `[demo] RESULT: PASS|FAIL`.

```
docker build --progress=plain -t osrr/decargroup__certifiable_uda_loc:demo .
docker run --rm --name osrr_cert_uda osrr/decargroup__certifiable_uda_loc:demo
```

Gotcha: `example_result/*.pkl` was pickled under the old package name `certifiable_mixtures`; demo.py aliases it.
Gotcha: importing `certifiable_uda_loc.utias_framework` first in a fresh interpreter triggers a circular
import; import `certifiable_uda_loc.analysis_machinery` (or run_monte_carlo) first, as the scripts do.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/decargroup__certifiable_uda_loc:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/decargroup__certifiable_uda_loc:demo osrr/decargroup__certifiable_uda_loc:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
