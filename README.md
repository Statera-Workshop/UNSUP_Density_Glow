# UNSUP_Density_Glow

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `content_generation.image_generation` |
| Learning paradigm (method) | unsupervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 (16 px) |
| Verdict | **pass** - converged, below the independent-pixel reference |
| Metric | test NLL (nats / dim, 16 x 16 dequantised) = **-1.466** (reference: chance / trivial baseline = 0.0891) |
| Training loss, first 10 % → last 10 % | -0.83305 → -1.54872 |
| Compute | 0.006 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Glow (Kingma & Dhariwal 2018) on flattened 16 x 16 crops: 6 steps of actnorm (data init) + invertible linear map (orthogonal init, log|det| by slogdet) + affine coupling; inputs standardised with the train mean / std (the Jacobian is added back); 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/unsup_b.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/unsup_b.py --model glow
python - <<'EOF'
import json; print(json.load(open("runs/unsb_glow/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
