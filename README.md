# patternagent: result files

Raw result files for the paper "A data-analysis agent with provable control of false claims".
The code, the frozen study plans and the running results log (`bench/RESULTS.md`) are in the
code archive, doi.org/10.5281/zenodo.25307705 (all versions; github.com/lyuhongju1/patternagent).

Copy the `results/` folder to `bench/results/` in the code repository. The analysis scripts in `bench/` and
`scripts/make_figures.py` then read these files directly.

## Contents

Each study folder holds `results.jsonl` (one row per run), `meta.json` (code version, model,
settings, start time) and, for agent runs, `runs/<table>_<variant>_<arm>_<rep>/` with the
full transcript, the test ledger and the report.

| Folder | Study |
|---|---|
| `eval_agent_r1..r3`, `eval_placebo_r1`, `eval_backbone_r1`, `table_run2` | six-column evaluation (agent, placebo, bare model, survey) |
| `exact_*` | six-column evaluation rescored with finite-sample p-values |
| `compare_*` | fixed scripted searches on the six-column tables |
| `wp3_adversary`, `wp3_addendum` | scripted dredger on noise tables (Fig. 2) |
| `wide_agent`, `wide_fixed`, `wide_survey`, `wide_unchecked` | 40-column benchmark, with and without the check |
| `replay_bonf`, `replay_bonf_wide`, `replay_bonf_confirm` | full-data correction over logged tests |
| `real_v1`, `confirm_pick` | real-table study and comparator pilot |
| `confirm_v1`, `confirm_m2` | confirmatory study, first and second model |
| `rescore_pairwise.jsonl` | pairwise rescoring of the confirmatory runs |
| `reconfirm_fresh.jsonl`, `reconfirm_fresh_seed.json` | fresh-seed rerun of the held-out check |
| `partial_v1`, `partial_screen_cache` | partial-null controls on the confirmatory tables |
| `necessity_pilot`, `necessity_pilot2`, `necessity_pilot3` | pilots with unlogged summaries |
| `*_screen_cache` | cached pairwise screens (recomputable) |
| `*_analysis.txt`, `*_stdout.log` | analysis outputs and run logs |

## License

CC BY 4.0, see `LICENSE`. The public tables keep their original licenses (see `bench/confirm_data.py`).
