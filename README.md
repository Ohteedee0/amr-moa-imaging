# amr-moa-imaging

An open, reproducible pipeline that predicts an antibiotic's **mode of action** in *E. coli*
from brightfield microscope images, reimplementing the deep-learning approach of
*Deep learning recognises antibiotic modes of action from brightfield images* (bioRxiv, 2025)
on the public dataset S-BIAD1851.

**Status:** setup (Phase 0). No results yet.

## Layout

```
README.md          what, why, how to run, results
environment.yml    exact package versions (coming in setup step 0.3)
data/              NOT committed; data/README.md says how to download
notebooks/         exploration only
src/               reusable code (dataset, model, train, evaluate)
configs/           one file per experiment
results/           metrics tables and figures
docs/decisions.md  decision log
```

## Licence

MIT, see [LICENSE](LICENSE).
