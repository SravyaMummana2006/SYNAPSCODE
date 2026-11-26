# Changes Summary (`polish/pre-application`)

## What Changed
- Light-touch documentation & verification pass (no new features).
- Updated `README.md` to explicitly label Tree-Sitter C++ support as a prototype (`multilang/tree_sitter_detector.py`, covered by unit tests only and not evaluated on the 60-pair Python benchmark), added a `Known Limitations` section highlighting the 60-pair / 5-problem benchmark scope, and aligned the overall Precision (`80.00%`), Recall (`96.00%` overall / `100.00%` LLM subset), and pairwise runtime (`0.548 ms`) with the executed `eval.py` output.
- Updated `results/evaluation_metrics.json` from running `eval.py` (pairwise timing fields updated; all accuracy/AUC/F1 metrics identical).
- Added `docs/verification_log.md`.

## Verified Metrics & Commands
- `py -3.11 tests\test_baseline.py`: **7 passed**
- `py -3.11 tests\test_ast_engine.py`: **6 passed**
- `py -3.11 tests\test_multilang.py`: **3 passed**
- `py -3.11 dataset\validate_dataset.py`: **35 files parsed, 175 functional tests passed, 60 labeled pairs verified**
- `py -3.11 eval.py`: **Overall ROC-AUC 92.80%, Precision 80.00%, Recall 96.00%, F1 87.27%; LLM subset Recall 100.00%**.

## Remaining Limitations / Unverified Items
- JPlag v5.1.0 external comparison (`benchmark_jplag.py`) was not re-executed in this session.
- Tree-Sitter C++ remains a unit-tested prototype without a multi-language labeled benchmark.
