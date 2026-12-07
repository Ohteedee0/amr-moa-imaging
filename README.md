# amr-moa-imaging

An open, reproducible pipeline that predicts an antibiotic's **mode of action** in *E. coli*
from brightfield microscope images, reimplementing the deep-learning approach of
*Deep learning recognises antibiotic modes of action from brightfield images* (bioRxiv, 2025)
on the public dataset S-BIAD1851.

**Status:** setup (Phase 0). No results yet.

## Layout

```
README.md          what, why, how to run, results
environment.yml    exact package versions
data/              NOT committed; data/README.md says how to download
notebooks/         exploration only
src/               reusable code (dataset, model, train, evaluate)
configs/           one file per experiment
results/           metrics tables and figures
docs/decisions.md  decision log
```

## Setup

1. Install [Miniforge](https://github.com/conda-forge/miniforge) (free conda + mamba).
2. From the repo folder, in the Miniforge Prompt:

   ```
   mamba env create -f environment.yml
   conda activate amr-moa
   python -c "import torch, timm; print(torch.__version__, timm.__version__, torch.cuda.is_available())"
   ```

The default PyTorch install is CPU-only. For GPU training, see the note at the top of `environment.yml`.

## Licence

MIT, see [LICENSE](LICENSE).
