# Reproducibility

The manuscript is grounded in the related executable portfolio components:

- [Cargo Scan Consistency Lab](https://github.com/Hafiz-IIT/cargo-scan-consistency-lab)
- [EXIM Document Truth Bench](https://github.com/Hafiz-IIT/exim-document-truth-bench)
- [EXIM AI Evidence-Gated Autonomy](https://github.com/Hafiz-IIT/EXIM-AI-Evidence-Gated-Autonomy)

Future empirical work should record datasets, sensor assumptions, preprocessing, evidence provenance, thresholds, seeds and raw evaluation outputs.
## Completed local extraction smoke

A local Ollama run with `qwen2.5:1.5b` processed one synthetic invoice OCR fixture. It returned nine candidate fields; all nine passed the repository's field-labelled OCR-line grounding checks. The run is archived at [CI run 51776122288](https://github.com/Hafiz-IIT/exim-document-truth-bench/actions/runs/51776122288). This verifies that the local inference-to-grounding path executes on that fixture. It is not field-level precision/recall, semantic correctness, confidence calibration, or validation on real shipment documents.
