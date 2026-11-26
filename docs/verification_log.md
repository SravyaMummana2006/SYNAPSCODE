# SynapsCode Verification Log

## 1. Unit Tests (Python 3.11.9)

Commands run on `2026-11-26`:
```powershell
cd "C:\Users\Sravya mummana\SYNAPSCODE"
py -3.11 tests\test_baseline.py
py -3.11 tests\test_ast_engine.py
py -3.11 tests\test_multilang.py
```

Outputs:
- `tests/test_baseline.py`: `Ran 7 tests in 0.008s — OK`
- `tests/test_ast_engine.py`: `Ran 6 tests in 0.001s — OK`
- `tests/test_multilang.py`: `Ran 3 tests in 0.006s — OK`

## 2. Dataset & Functional Equivalence Validation

Command run on `2026-11-26`:
```powershell
py -3.11 dataset\validate_dataset.py
```

Output summary:
- `PASSED: All 35 Python source files successfully parsed by AST.`
- `PASSED: Executed 175 functional tests across all variants.`
- `Total labeled pairs: 60` (`25` positive, `35` negative across `5` problem sets).

## 3. Benchmark Evaluation (`eval.py`)

Command run on `2026-11-26`:
```powershell
py -3.11 eval.py
```

Output:
```text
Metric                         | Baseline (Token Winnowing) | Proposed (AST Winnowing)
--------------------------------------------------------------------------------------
ROC-AUC (Overall)              |                    85.49% |                  92.80%
Optimal Threshold              |                   0.0365 |                 0.2729
Precision (at optimal)         |                    74.19% |                  80.00%
Recall (at optimal)            |                    92.00% |                  96.00%
F1-Score (at optimal)          |                    82.14% |                  87.27%
Mean Pairwise Time             |               1.211 ms |             0.548 ms
Std Pairwise Time              |               0.302 ms |             0.130 ms

LLM Subset:
ROC-AUC (against LLM)          |                    84.29% |                  93.43%
Precision (against LLM)        |                    52.94% |                  62.50%
Recall (against LLM)           |                    90.00% |                 100.00%
F1-Score (against LLM)         |                    66.67% |                  76.92%
```

## Notes
- JPlag v5.1.0 comparative values in `README.md` (`89.94%` ROC-AUC, `70.00%` LLM recall, `81.63%` F1, `95.45%` Precision, `~33 ms`) were not re-run in this session (requires JPlag jar / Java runtime via `benchmark_jplag.py`).
