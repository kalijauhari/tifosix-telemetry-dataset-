# TifosiX Telemetry Dataset (Synthetic, GitHub-ready)

This dataset simulates Formula 1–style telemetry events to support training, testing, and validation of:
- **Safety Intelligence** (risk scoring / anomaly detection)
- **Strategy Recommendation** (recommendations conditioned on risk)
- **Governance Approval** (approval gating)
- **Fan Engagement** (safe narrative generation)

## Splits
- Train: **8,000** rows
- Validation: **2,000** rows

## Files
- `train/tifosix_train.csv`
- `train/tifosix_train.jsonl`
- `validation/tifosix_validation.csv`
- `validation/tifosix_validation.jsonl`
- `label_mapping.json`

## Labels
- Classification: `severity` (low/medium/high/critical)
- Regression: `risk_score` (0–100)
- Anomaly detection: `anomaly_injected` (boolean)

See `label_mapping.json` for numeric label mapping.

## Notes
This dataset is **synthetic** and intended for demos and pipeline validation.
