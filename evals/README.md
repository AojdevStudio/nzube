# Prompt-quality evaluation starter

These are synthetic acceptance cases, not previously executed tests or production reports. `cases/core.json` contains inputs and expected properties. No exact golden prompt is required: multiple outputs can satisfy the same intent.

Run the same cases with a simple baseline lacking selected guidance and with Nzube's selected guidance. Record provider/model, source hashes, app revision, inputs, outputs, evaluator findings, latency, and billing information where measurable. Use identical request evidence in both conditions. Keep private live samples outside this directory.

Evaluate complete results with `rubric.md`. Use deterministic checks for literal boundaries plus human or independent review for semantic quality; do not rely on the generating model's confidence. Record disagreements rather than hiding them in one aggregate score.

No runner or framework is chosen. Implement the smallest executable evaluator once the generation contract exists. Do not publish a quality claim until measurements exist.
