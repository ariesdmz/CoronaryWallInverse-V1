# Program guide

The two calibration sections are A14 and B12. The two calibration frequencies are 1.00 and 1.40 Hz. The test uses I10, A10, A18, B09 and B17 under the 1.20 Hz load. All three loads use three harmonics. In the coupled tests, luminal pressures at the observation planes are solved from prescribed boundary data. Reference internal pressures do not enter the fit.

## What to run

Run the following modes from the distribution root with `python run.py MODE`. Add `--output PATH` to choose a new directory. Without that argument the directory is named by mode and time. Do not reuse a previous output path. Every scientific run checks the bundled replay and table manifests. The `verify` mode also checks the complete delivered package. Changing a source file invalidates its original checksum.

| Mode | Computation | Files to read |
| --- | --- | --- |
| verify | Validate the distributed inputs, solver sources and tables, using the standard library. | Terminal log |
| quick | Fit the axial response of 0067 with nominal thickness and loading, integrate the two-parameter posterior, then score and draw the results. | `index.html`, `scores.csv` and `holdout/waveforms.csv` |
| three | Refit the six combinations of 0067–0069 and local/axial static responses using quadrature. | `scores.csv` |
| nominal | Refit all six combinations with two and five unknowns. The five-parameter fits use thickness-conditioned Metropolis–Hastings. | Twelve rows in `scores.csv` and a separate `seal.json` per fit |
| benchmark | Check derivatives and rerun finite-difference, tangent and adjoint timing comparisons. | `timings.json`, `benchmark_summary.json`, `adjoint_benchmark.json` and `plots/` |
| archive | Verify the derivatives and the original 24 posterior records, then rebuild the summary and three figures from those records. | `posterior_summary.json`, `scores.csv` and `plots/` |
| full | Run the matched benchmark, 24 posterior calculations, independent integration and scoring. | As above, plus `independent_joint_check.json` and per-fit logs |

The default worker count is one. For a throughput test, `python run.py full --workers 3` runs selected fits concurrently. Use a quiet machine for comparative timing. A run in which a sampler fails its statistical diagnostics can still complete correctly. The convergence failures are part of the sampler comparison. Inspect `samplers` in `posterior_summary.json` before interpreting the estimates. Successful file checks do not demonstrate identifiability or convergence.

## From inputs to scores

The numerical scripts are in `replay/cmame_bayes_2026-12-08/`. The sibling directories supply geometry-dependent static coefficients and calibration inputs. Relative paths are significant.

1. `bayes_problem.py` reads the calibration data from `case_public.npz` and defines the likelihood. `compliance_coordinates.py` maps the parameters and enforces the thickness bounds. `graph_tangent.py` solves the reduced pressure system and differentiates it. The local response and the axially coupled response use the same observation locations.
2. `run_posterior.py fit` saves fitted parameters and predictions. `posterior.npz` holds the parameter samples or quadrature points and weights. `prediction.npz` contains a 96-point cycle and an array of shape 3 × 5 × 96 for lower bound, median and upper bound. `seal.json` records input and output hashes, sections, loads, intervals and diagnostics.
3. `run_posterior.py score` checks the seal, then uses `case_truth.npz` to evaluate the withheld area waveforms and assigned wall properties. Fit and score are distinct executions. Both inputs and references are available in the archive, so the split is procedural.
4. `plot_holdout.py` requires a completed score. It reads only the withheld area from the numerical truth archive, reconstructs each section waveform and checks the pooled error before drawing. Example for an individual fit from a three-case run:

~~~bash
python plot_holdout.py outputs/three_example/posterior/imagecas_0069_local_nominal_2D_quadrature --output outputs/view_0069
~~~

Replace `outputs/three_example` with your actual output directory.

5. `ridge_posterior.py` constructs the thickness-conditioned proposal. `mcmc.py` and `global_posterior.py` provide the comparison samplers. `run_study.py` and `run_conditioned.py` coordinate the posterior runs. `summarize_posterior.py` verifies the seals and computes the paired summaries. `independent_joint_check.py` checks the 0067 axial posterior by importance sampling.
6. `benchmark_inverse.py` compares the exact Jacobian with two-point finite differences. `benchmark_adjoint.py` times the scalar gradient. `verify_graph_tangent.py` checks sensitivity, equilibrium and adjoint identities. `plot_inverse_benchmark.py` draws the timing, interval and sampler comparisons.

## Reading the results

- `median_kPa_s` and `low95_kPa_s` / `high95_kPa_s` describe wall viscosity. The stored SI value in Pa·s is divided by 1000. The fitted quantity is the product of modulus and wall time constant.
- `viscosity_error_pct` compares the posterior median with the assigned numerical viscosity. `waveform_L2_error_pct` compares the posterior median waveform with the reference by a relative norm over all five test sections. `max_delta_pp` is the larger absolute deviation of these two percentages from the matching archived score, in percentage points. In `archive` mode this comparison is against the same records.
- Quadrature checks use a tolerance of 0.00001 percentage points for the two errors. Floating-point arithmetic, timing and chain trajectories can change across systems. The MCMC results include diagnostic flags and raw deviations without an exact-equality requirement. The six nominal interval ratios are available as `pairs[].interval_width_ratio`.
- This archive covers the inverse analysis corresponding to Tables 5–7 and Figures 9–10 and S13. The other table values in `tables/` document the paper at publication precision. Table copies alone are not numerical regeneration of those experiments. A local author edition has additional, separately documented modules.
