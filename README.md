# GATOracle Prototype

This repository contains a lightweight scaffold for a `GATOracle` prototype that is intended to plug into CellOracle's `Oracle` and `Links` workflow.

The current scaffold focuses on:

- a public `GATOracle` orchestration class
- an `OracleAdapter` that extracts graph-ready inputs from a CellOracle `Oracle`
- a `LinksAdapter` that maps inferred edges back into a CellOracle-like `Links` object
- a trainable hybrid attention-style edge scorer and a CellOracle-style linear baseline
- a synthetic benchmark harness for development and regression testing

## Intended flow

```python
from gatoracle import GATOracle, GATOracleConfig

cfg = GATOracleConfig()
model = GATOracle(config=cfg)
model.fit(oracle, cluster_name_for_grn_unit="louvain_annot")
links = model.get_links()
```

## Benchmarking

```python
from gatoracle.evaluation import BenchmarkRunner

runner = BenchmarkRunner()
report = runner.run_synthetic_benchmark(random_seed=7)
print(report.summary())
```

```python
from gatoracle.evaluation import BenchmarkRunner

runner = BenchmarkRunner()
report = runner.run_celloracle_tutorial_benchmark(
    vendor_root="vendor/CellOracle",
    clusters=("MEP_0", "GMPl_0"),
    random_seed=7,
)
print(report.summary())
```

## Notes

- The code intentionally avoids importing CellOracle directly at module import time.
- Protocols and lightweight data containers are used so the scaffold is testable before wiring in the real CellOracle dependency.
- The current benchmark compares against a CellOracle-style linear baseline implemented locally.
- The real-data benchmark now uses tutorial assets shipped inside a local CellOracle checkout.
- Full import of the saved CellOracle `Oracle` object is still limited by upstream dependency/version mismatches, so the prototype currently reads the packaged `h5ad`, parquet prior, and saved tutorial `Links` artifact directly.
