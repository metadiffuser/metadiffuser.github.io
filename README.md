# MetaDiffuser

**MetaDiffuser: Diffusion Model as Conditional Planner for Offline Meta-RL** (ICML 2023)

- [Project Page](https://metadiffuser.github.io/)
- [ICML 2023 Proceedings](https://proceedings.mlr.press/v202/ni23a.html)
- [arXiv](https://arxiv.org/abs/2305.19923)
- [Code & Per-Seed Logs (`metadiffuser-code.zip`)](https://metadiffuser.github.io/codes/metadiffuser-code.zip)

## Five-Seed Reproduction & Code Release

To support long-term reproducibility following the deprecation of legacy `mujoco_py`, we release an updated, self-contained PyTorch implementation migrated to DeepMind `mujoco` together with a full five-seed evaluation:

- **150 per-seed evaluation logs** (`6` environments × `5` methods × seeds `0..4`, `50` checkpoints per log; `7,500` checkpoints total) in `results/runs/` inside [`codes/metadiffuser-code.zip`](https://metadiffuser.github.io/codes/metadiffuser-code.zip).
- Unsmoothed learning curves and summary tables generated directly from raw per-seed JSON logs using population standard deviation (`ddof=0`), with completeness checks enabled by default.
- Because simulator versions differ, raw returns from DeepMind `mujoco` are reported separately and are not directly comparable to the original `mujoco_py` numbers in the ICML 2023 paper.

### Quick Verification

Unzip `metadiffuser-code.zip`, enter `metadiffuser-repro/`, and regenerate all tables and figures from the bundled logs:

```bash
python plot_results.py --runs-dir results/runs --ref results/dataset_stats.json --out-dir regenerated
diff -u results/table1.csv regenerated/table1.csv
diff -u results/table2.csv regenerated/table2.csv
```
