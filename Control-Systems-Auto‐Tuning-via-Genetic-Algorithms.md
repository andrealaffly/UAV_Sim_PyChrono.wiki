# UAV Controller Tuning & Sensitivity Analysis Guide

This simulator allows automated tuning of the controller's gains in simulation using genetic algorithms (GAs).

Some controllers involve a large number of user-defined tunable gains.  This simulator allows a sensitivity analysis of these gains using 

- Morris method
- Sobol' method (Variance-based sensitivity analysis)

The sensitivity analysis is performed via [SALib](https://salib.readthedocs.io/en/latest/).

The GA-based tuning is performed via [DEAP](https://deap.readthedocs.io/en/master/) and [PYMOO](https://pymoo.org/)

**(Integrated GA Tuner + SALib Sensitivity Workflow)**

Thus, we propose the following approach:

1. Use the sensitivity analysis tool to select a subset of tunable parameters of high-impact on the closed-loop system's performance in `acsl_pychrono/ga_tuner/ga_config/param_config.py`.

2. Use the GA tuner API (Application Programming Interface) to optimize the selected controller gains.

## What this guide covers
- [Prerequisites](#1-prerequisites)
- [Sensitivity Analysis Usage Guide](#2-sensitivity-analysis-usage-guide)
- [Genetic Algorithm Tuner Usage Guide](#3-genetic-algorithm-tuner-usage-guide)

## Sensitivity Analysis Index

- [Recommended Steps](#1-recommended-steps)
- [Project Architecture](#2-project-architecture)
- [Metrics](#3-metrics)
- [Command Line Interface (CLI) Options](#4-command-line-interface-cli-options)
- [Core run modes](#5-core-run-modes)
- [Recommended execution profiles](#6-recommended-execution-profiles)
- [Staged workflow](#7-staged-workflow-recommended)
- [Output files and structure](#8-output-files-and-structure)
- [Convert Morris results to CSV](#9-convert-morris-results-to-csv)
- [Reading the results correctly](#10-reading-the-results-correctly)
- [Common Issues](#11-common-issues)

## Genetic Algorithm Tuner Index
- [Overview of the GA tuner](#1-what-this-tuner-does)
- [Environment setup](#2-prerequisites)
- [Quick start](#3-quick-start)
- [Practical configuration profiles](#4-practical-configuration-profiles)
- [How to configure GA settings](#5-how-to-configure-ga-settings)
- [Configuration map (reference)](#6-configuration-map-reference)
- [Practical tuning workflow](#7-practical-tuning-workflow)
- [Outputs and artifact structure](#8-outputs-and-artifact-structure)
- [API usage (optional)](#9-api-usage-optional)
- [Common pitfalls and fixes](#10-common-pitfalls-and-fixes)
- [Quick checklist](#11-quick-checklist-)

# 1. Prerequisites

If PyChrono is not installed yet, please follow the [installation guide](https://github.com/andrealaffly/UAV_Sim_PyChrono/wiki/how-to-install-pychrono) in the project wiki. All required packages listed below should be included in the project environment.

Use the same environment as the simulator. The required packages are:

- `pychrono`
- `SALib`
- `deap`
- `pymoo`
- `numpy`
- `scipy`

To check the installed packages in the Conda environment, run the following command inside your project environment (the default name is `chrono_v9` if you followed the guide):

```bash
conda activate chrono_v9
conda list
```
Change `chrono_v9` to your actual Conda environment name if it does not match.
This prints all installed packages and their corresponding versions.

A quick dependency check can be run with this command:
```bash
python -c "import SALib, numpy, scipy, deap, pymoo; print('Sensitivity & GA deps OK')"
```

If there are import errors, install the necesary dependencies with pip and check imports:

```bash
pip install SALib numpy scipy deap pymoo
python -c "import SALib, numpy, scipy, deap, pymoo; print('Sensitivity & GA deps OK')"
```

# 2. Sensitivity Analysis Usage Guide

This guide explains how to run the SALib-based MRAC sensitivity workflow and how to use the results to improve tuning decisions.


## 1. Recommended Steps

Use this steps if you are new to the project:

1. Confirm that the baseline simulator runs correctly.
2. Run Morris-only with very small sample settings.
3. Confirm output pickle files are created.
4. Run full Morris plus Sobol with moderate sample sizes.
5. Use top parameters to refine GA tuning selections.

## 2. Project Architecture

Primary script:

- `salib_mrac_pipeline.py`

Framework backend:

- `mrac_sensitivity_analysis.py` (`MRACSensitivityFramework`)

Post-processing helper:

- `SA_process.py`

## 3. Metrics

For each parameter sample, the pipeline evaluates six metrics:

- `attitude_tracking_error`
- `angular_velocity_tracking_error`
- `rotational_control_effort`
- `position_tracking_error`
- `velocity_tracking_error`
- `translational_control_effort`

Then it computes sensitivity indices:

- Morris screening (`mu`, `mu_star`, `sigma`, `mu_star_conf`)
- Sobol indices (`S1`, `ST`)

### 3.1 Metric Interpretation

Morris indices:

- `mu`: signed mean elementary effect.
  Use it to see direction on average.
  Positive means increasing the parameter tends to increase the metric; negative means the opposite.
- `mu_star`: mean absolute elementary effect.
  Use it as the main Morris importance ranking score.
  Larger `mu_star` means stronger overall influence, regardless of sign.
- `sigma`: standard deviation of elementary effects.
  Use it to detect nonlinearity and interactions.
  Large `sigma` means the parameter effect changes across the sampled space.
- `mu_star_conf`: confidence interval (uncertainty) around `mu_star`.
  Use it to judge ranking stability.
  Smaller values indicate more reliable `mu_star` estimates.

Sobol indices:

- `S1`: first-order sensitivity index.
  Fraction of output variance explained by that parameter alone.
- `ST`: total-order sensitivity index.
  Fraction of output variance explained by that parameter plus all of its interactions.

Interpretation shortcut:

- High `S1` and high `ST`: strong direct effect.
- Low `S1` but high `ST`: mostly interaction-driven effect.
- `ST - S1`: rough interaction contribution.

## 4. Command Line Interface (CLI) Options

The tool's entry point **salib_mrac_pipeline.py** has the following CLI options:

- `--output-dir`: destination folder for pickle results
- `--morris-N`: Morris sample budget (higher means more robust screening)
- `--num-levels`: Morris discretization levels
- `--top-k`: number of top parameters passed from Morris to Sobol
- `--sobol-n`: Sobol base sample count
- `--parameter-mode`: parameter family subset (`comprehensive`, `adaptive_only`, `reference_only`, `pid_only`, `modification_only`)
- `--selection-metric`: metric used to rank/select top parameters for Sobol
- `--morris-only`: stop after Morris
- `--sobol-only`: run Sobol without Morris stage
- `--sobol-from-param-config`: use all selected parameters directly for Sobol
- `--no-normalize`: disable metric normalization
- `--no-cleanup`: keep verbose simulation logs


## 5. Core Run Modes

### Full workflow (Morris then Sobol)

```bash
python salib_mrac_pipeline.py
```

Start here only after a Morris smoke test has succeeded.

### Morris-only screening

```bash
python salib_mrac_pipeline.py --morris-only
```

### Sobol-only using all parameters from `param_config.py`

```bash
python salib_mrac_pipeline.py --sobol-only --sobol-from-param-config
```

### Custom workers and output folder

```bash
python salib_mrac_pipeline.py \
  --output-dir mrac_sensitivity_results \
  --n-workers 4
```

## 6. Recommended Execution Profiles

Smoke test (fast validation):

```bash
python salib_mrac_pipeline.py --morris-N 4 --sobol-n 32 --top-k 4 --n-workers 2
```

Balanced exploratory run:

```bash
python salib_mrac_pipeline.py --morris-N 20 --sobol-n 256 --top-k 8 --n-workers 4
```

Heavier analysis run:

```bash
python salib_mrac_pipeline.py --morris-N 40 --sobol-n 512 --top-k 10 --n-workers 6
```

Increase sample sizes only after confirming stable and interpretable results.

## 7. Staged Workflow (Recommended)

1. Run Morris-only with moderate `--morris-N`.
2. Inspect top parameters for the most important metric (for example `position_error`).
3. Re-run with Sobol on selected top-k parameters.
4. Increase sample counts only after pipeline behavior is stable.
5. Feed influential parameters into GA tuning subset selection.

Practical tip:

- Keep `--selection-metric` aligned with your control objective (for example, trajectory accuracy vs. control effort).

## 8. Output Files and Structure

Default output directory:

- `mrac_sensitivity_results`

Generated pickles:

- `salib_morris_multi_metric_<timestamp>.pkl`
- `salib_sobol_multi_metric_<timestamp>.pkl`

When cleanup is disabled, additional simulation logs may remain under:

- `<output-dir>/simulations`
- `logs/mrac_sensitivity`
- `simulation_logs`

## 9. Convert Morris Results to CSV

`SA_process.py` converts one Morris pickle to a flat CSV table.

Steps:

1. Edit input `path` in `SA_process.py`.
2. Optionally edit output CSV filename.
3. Run:

```bash
python SA_process.py
```

Typical columns:

- `metric`
- `parameter`
- `mu`
- `mu_star`
- `sigma`
- `mu_star_conf`

![Morris Output](images/Morris_output_example.png)

## 10. Reading the Results Correctly

Morris interpretation:

- high `mu_star`: parameter has strong overall influence
- high `sigma`: effects are nonlinear and/or interaction-heavy
- large `mu_star_conf`: ranking uncertainty is high, so increase samples before trusting close rankings

How to read `mu` vs `mu_star`:

- if `mu` is near zero but `mu_star` is high, the parameter likely has mixed positive/negative effects across regions
- if both `mu` and `mu_star` are high and same-sign behavior is consistent, the parameter effect is strong and directional

Sobol interpretation:

- `S1`: first-order direct influence
- `ST`: total influence including interactions
- if `ST` is much larger than `S1`, interactions are important
- if both are small, parameter influence is likely weak for that metric

Decision heuristic:

1. prioritize high `ST` parameters
2. compare with `S1` to detect interaction-heavy parameters
3. move top candidates into GA tuner parameter subsets

For first-time implementation, keep a small shortlist (for example, the top 5 to 10 parameters) before expanding.

## 11. Common Issues

### `SALib is not installed`

```bash
pip install SALib
```

### Very slow runs

- Lower `--morris-N` and `--sobol-n`.
- Reduce worker count if the machine is saturated.
- Keep simulator visualization disabled in mission/evaluator settings.

If parallel runs overload your machine, reduce `--n-workers` before reducing sample quality too much.

### Many unstable samples

- Reduce parameter-space size (`--parameter-mode`).
- Narrow bounds through config/selection.
- Run Morris first and Sobol on smaller subsets.


# 3. Genetic Algorithm Tuner Usage Guide

`ga_tuner` implements an automatic tuning pipeline based on Genetic Algorithms (GAs), serving as an add-on to the PyChrono UAV simulator for optimizing controller parameters.

## 1. What this tuner does

The GA tuner:

- Selects controller parameters (PID or MRAC-family)
- Runs simulator-based evaluations
- Supports multi-objective Pareto optimization
- Supports single-objective weighted-sum optimization
- Saves solution logs for post-analysis

Primary entry point:

- `acsl_pychrono/ga_tuner/run_tuner.py`


## 3. Quick start

From repository root, run:

```bash
python acsl_pychrono/ga_tuner/run_tuner.py
```

`run_tuner.py` loads `TUNING_CONFIG`, builds a tuner, runs optimization, prints progress, and saves Pareto logs.

## 4. How to Configure GA Settings
### Overview

| File | Purpose |
|------|---------|
| `ga_config.py` | library (DEAP/PYMOO), algorithm, population size, number of generations, crossover rate, mutation rate, selection method, tournament size, controller type, search space type, survival penalty (advanced), initial seeding (advanced) |
| `param_config.py` | Which parameters to tune (per-controller selections) |
| `evaluator_config.py` | Evaluator type (inner/outer/combined), parallel workers, log directory |
| `metrics_config.py` | Single vs multi-objective, metric weights, normalization |
| `mission_config.py` | Trajectory, duration, etc. mirroring `acsl_pychrono/config/config.py` |

### 4.1 Start with a clear tuning objective

Before touching any GA parameter, decide:

- Which controller you are tuning (Currently, `PID` and classical `MRAC` are supported).
- Whether you want one best solution (single-objective, with weights for metrics defined by you) or a Pareto tradeoff set (multi-objective).
- Which mission scenario represents your goal, for example, to stress-test MRAC performance, consider using `params/user_defined_trajectory/rollercoaster_trajectory1p2.json`
- GA settings should be chosen based on objective complexity and computation budget. Details will be discussed in the following sections.

### 4.2 `ga_config.py` settings

#### `controller_type`

- Pick the controller you will deploy/test later.
- Parameter spaces differ between controllers; changing controller changes both bounds and sensitivity. 

#### `algorithm` (`DEAP` or `PYMOO`) and `pymoo_variant`

- Use `PYMOO` for most many-objective workflows.
- Keep `pymoo_variant="NSGA3"` if optimizing all 6 metrics since NSGA-III are robust for many-objective Pareto search.

#### `population_size` and `num_generations`
Start small to validate pipeline correctness first, for example:
- First smoke run: very small values (for example 8-16 population, 3-5 generations).
- Regular exploratory run: moderate values (for example 20-40 population, 10-25 generations).
- Final run: increase only after verifying stability and useful metric progress.

#### `crossover_rate` and `mutation_rate`

Interpretation:
- Crossover exploits good regions; mutation explores new regions.
- Balance controls exploration vs convergence speed.

Guidance:
- Keep crossover relatively high and mutation modest as a default baseline.
- If population converges too early, increase mutation slightly.
- If search is too noisy, reduce mutation.

#### `search_space_type` (`local` vs `global`)

Interpretation:
- Local search converges faster but may miss better distant regions.
- Global search explores more, but needs more evaluations.

Guidance:
- `local`: use when refining around known good gains.
- `global`: use when no good baseline exists or you suspect local minima.

#### Seeding controls: `seed_with_default_gains`, `additional_seed_vectors`, `custom_reference_vector`

Interpretation:
- Seeding gives GA at least one feasible anchor.
- Good seeds improve early-generation quality and reduce wasted unstable evaluations.

Guidance:
- Keep `seed_with_default_gains=True` for first runs.
- Use `custom_reference_vector` for iterative refinement runs where you already tuned once (can be either the GA-optimized gains or hand-tuned gains).
- Add `additional_seed_vectors` only when you have trusted prior solutions.

#### Reproducibility and selection controls: `random_seed`, `selection_method`, `tournament_size`, `verbose`

- Set `random_seed` when comparing experiments fairly.
- Increase `tournament_size` for stronger selection pressure; reduce it for diversity.
- Keep `verbose=True` for console outputs.

#### Survival penalty (`survival_penalty.*`)

- Keep survival penalty enabled for unstable search spaces.
- Keep `penalty_base` significantly larger than normalized metric magnitudes, for example:
```
penalty_base: float = 1000.0
```
- Modify `expected_duration` accordingly.

Penalizing early crashes creates a useful "gradient": longer survival is better than immediate failure. This helps GA move from unstable to stable regions faster.

### 4.3 `param_config.py` settings

#### Parameter subset
- For PID parameters, the gains can be configured via custom list, for example:
```
TUNING_SELECTIONS = {
    "PID": [
        "KP_tran_x", "KP_tran_y", "KP_tran_z",
        "KI_tran_x", "KI_tran_y", "KI_tran_z",
        "KD_tran_x", "KD_tran_y", "KD_tran_z",
    ]
}
```
PID gains are also grouped into "all", "translational", "rotational", "proportional", "integral", "derivative" labels for convenient implementation.
```
TUNING_SELECTIONS: Dict[str, Union[str, list, dict]] = {
    "PID": "all",
}
```

- For MRAC parameters, the Q matrices and adaptive-rate matrices must be Symmetric, Positive Definite (SPD) matrices. We use Cholesky decomposition to preserve this property throughout tuning. Therefore, we tune entries of Cholesky lower-triangular matrices, and `ga_tuner` expands them to full matrices.
In `param_config.py`, users can choose the exact entries of the lower triangular matrices for adaptive gains and Q matrices factorized by Cholesky decomposition by using selection matrix.

For example:
```
TUNING_SELECTIONS: Dict[str, Union[str, list, dict]] = {
     "MRAC": {
         "q_tran": "diagonal",
         "gamma_x_tran": {
             "selection_matrix": [
                 [1],
                 [0, 1],
                 [0, 0, 0],
                 [0, 1, 0, 0],
                 [0, 0, 0, 0, 0],
                 [0, 0, 0, 0, 0, 0],
             ]
         },
         "gamma_r_tran": "full",
     },
}
```
In this case, diagonal entries of `q_tran`, full entries of `gamma_r_tran`, and (1,1), (2,2), (4,2) entries of `gamma_x_tran` will be tuned.

### Selection strategy
- Start small: tune a minimal subset first.
- PID: begin with one group, for example, translational:
```
TUNING_SELECTIONS: Dict[str, Union[str, list, dict]] = {
    "PID": "translational",
}
```
- MRAC-family: begin with diagonal selections for adaptive rates matrices.
- Expand to lower-triangular selections only after stable improvement.
- Dimensionality strongly affects optimization difficulty. Smaller subsets give faster feedback and clearer causality as the starting point.

### 4.4 `evaluator_config.py` settings

#### `EVALUATOR_TYPE` (`inner`, `outer`, `combined`)

- `inner`: tune inner loop performance (rotational dynamics).
- `outer`: tune outer loop performance (translational dynamics).
- `combined`: tune performance of both outer and inner loops with tradeoffs.

`Combined` is most common for real-world application scenarios.

#### Parallel and logging settings

- Use `n_workers` to cap machine load.
- Keep `use_processes=False` on macOS unless process mode is verified.
- Set `LOG_DIRECTORY` to the folder where you want to save the logs.
- Set `CLEAN_EVAL_FOLDERS=False` when debugging failed candidates. Set it to `True` to save space.


### 4.5 `metrics_config.py` settings

#### `multi_objective`

- `True`: use when you care about tradeoffs across multiple metrics.
- `False`: use when you need one scalar objective and one best candidate.

Multi-objective mode returns Pareto fronts; single-objective mode simplifies decision making but depends on weight quality.

#### `normalize_metrics`

- Keep `True` in most cases.

This prevents large-scale metrics from dominating optimization purely due to unit magnitude.

#### `inner_loop_weights` and `outer_loop_weights` (single-objective mode)

- Assign higher weight to mission-critical errors.
- Keep effort terms weighted lower unless actuator usage is a priority.

In weighted-sum mode, weights define the "importance" of optimization objective.

### 4.6 `mission_config.py` settings

- Keep visualization disabled during tunings.
- Keep mission conditions fixed while tuning GA settings.

## 5. Practical configuration profiles

Consider these profiles as starting points.

### Profile A: First smoke test (pipeline validation)

- Small population and generation counts.
- Narrow parameter subset. Start with minimal tuned subset.
- Parallel disabled.
- Cleanup disabled to inspect detailed simulation.

When to use:

- First run on a new machine/config.

### Profile B: Exploratory search

- Moderate population and generations.
- Combined evaluator.
- Multi-objective enabled.
- Parallel enabled with conservative worker count.

When to use:

- After smoke test passes and you want better Pareto coverage.

### Profile C: Iterative refinement

- `search_space_type="local"`.
- Seed with defaults and optionally with previously optimized best gains.
- Lower mutation to stabilize refinement.

When to use:

- After at least one successful broader search.

## 6. Configuration map (reference)

### 6.1 Algorithm and controller (`ga_config.py`)

Key fields:

- `controller_type`: `PID`, `MRAC`, `TwoLayerMRAC`, `HybridTwoLayerMRAC`, `HybridMRAC`, `FunnelMRAC`, `NonAdaptiveEBCI`
- `algorithm`: `DEAP` or `PYMOO`
- `population_size`
- `num_generations`
- `crossover_rate`
- `mutation_rate`
- `search_space_type`: `local` or `global`
- `seed_with_default_gains`: recommended `True`

Note: Use the same controller key in `param_config.py` under `TUNING_SELECTIONS` to select parameters for that controller.

Tip: Start with small population/generations for smoke tests, then scale up. 

### 6.2 Select tuned parameters (`param_config.py`)

`param_config.py` contains `TUNING_SELECTIONS` and is expanded by `param_utils.py`.

Selections:

- PID: use `"all"`, `"translational"`, `"rotational"`, `"proportional"`, `"integral"`, `"derivative"`, a list of parameter names, or `{ "groups": [...] }` with `PID_PARAMETER_GROUPS`.
- MRAC-family (SPD matrices): select per-matrix using `"full"`, `"diagonal"`, `{ "diagonal": [mask...] }`, or `{ "selection_matrix": [...] }` (lower-triangular masks).

The helper `get_tuned_parameters(controller_type)` validates and expands the parameter selection.

### 6.3 Evaluator and logging (`evaluator_config.py`)

Key fields:

- `EVALUATOR_TYPE`: `inner`, `outer`, or `combined`
- `LOG_DIRECTORY`: default `simulation_logs/...`
- `PARALLEL_CONFIG.enabled`
- `PARALLEL_CONFIG.use_processes` (keep `False` on macOS unless you have verified process mode)
- `CLEAN_EVAL_FOLDERS`

### 6.4 Objective mode and metric weights (`metrics_config.py`)

`MetricsConfig` fields:

- `multi_objective=True`: Pareto optimization
- `multi_objective=False`: weighted single objective
- `normalize_metrics`
- `inner_loop_weights`
- `outer_loop_weights`

### 6.5 Mission setup (`mission_config.py`)

Controls the simulation scenario used during optimization:

- `trajectory_type`
- `trajectory_data_path`
- `simulation_duration_seconds`
- `visualization_flag` (usually `False` for tuning)
- `wrapper_flag`

## 7. Practical tuning workflow

1. Choose controller in `ga_config.py`.
2. Select tuned parameters in `param_config.py`.
3. Choose evaluator (`combined` recommended for full behavior).
4. Set objective mode/weights in `metrics_config.py`.
5. Point mission config to your target trajectory.
6. Run `python acsl_pychrono/ga_tuner/run_tuner.py`.
7. Inspect the console summary and detailed logs in the output directory.

## 8. Outputs and artifact structure

Default root output directory:

- `simulation_logs/...`

During evaluation, temporary folders are created as `eval_*`.

After optimization, the tuner re-runs Pareto solutions and saves logs under:

- `simulation_logs/.../pareto_solutions`

If `CLEAN_EVAL_FOLDERS=True`, temporary `eval_*` folders will be removed.

### Example output (multi-objective)

```
Pareto front (n solutions):
  Solution 1:
    Tuned values: [-1.4193, -0.8763, ...]
    Combined metrics [attitude_error, angular_rate_error, rotational_effort, position_error, velocity_error, translational_effort]: [0.0123, 0.1676, 0.1585, 0.0561, 0.0681, 7.2547]
  Solution 2:
    ...
```

Single-objective mode returns one best solution with a scalar fitness value.

How to choose a final candidate from Pareto results:

1. Rule out unstable or unsuccessful candidates first.
2. Filter by acceptable control effort.
3. Compare remaining candidates on tracking metrics.
4. Replay top candidates in identical mission settings.
5. Visualize the performance like tracking metrics using the [plotter](https://github.com/andrealaffly/ACSL-flightstack-accessories) using the `.mat` workspace log files.

## 9. API usage (optional)

You can run from Python instead of the script entrypoint:

```python
from acsl_pychrono.ga_tuner import create_uav_ga_tuner, summarize_tuner_result
from acsl_pychrono.ga_tuner.ga_config.config import TUNING_CONFIG

config = TUNING_CONFIG

tuner = create_uav_ga_tuner(
    ga_config=config.ga,
    evaluator_config=config.evaluator,
    tuned_parameters=list(config.tuned_parameters) if config.tuned_parameters else None,
    mission_overrides=dict(config.mission_overrides) if config.mission_overrides else None,
)

result = tuner.optimize(verbose=config.ga.verbose)

summarize_tuner_result(tuner, result)
```

## 10. Common pitfalls and fixes 

### Optimization is too slow

- Reduce `population_size` and `num_generations` for debug runs.
- Disable visualization.
- Enable parallel evaluation when applicable.
- Tune fewer parameters first, then expand.

### Instability / overflow warnings

This is expected for aggressive MRAC gains. The evaluator penalizes unstable runs. 

### Bad objective scaling

- Keep `normalize_metrics=True`.
- In single-objective mode, check that weights reflect your true priorities and take the scales of different metrics into consideration. For example, the position tracking error is usually around 0.01 base while the translational control effort is usually around 10.

### Results are inconsistent

- Set consistent `random_seed` for reproducibility.
- Avoid changing mission settings between comparison runs.
- Since the GA is heuristic and stochastic, it is impossible to generate exactly the same results across different runs.

## 11. Quick checklist ✅

- Environment activated (`conda activate chrono_v9`)
- Tuning config matches desired controller
- Parameter selection is valid for that controller
- Evaluator type and objective mode set
- Logs appear under `simulation_logs/...`
