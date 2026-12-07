# Contributing

Contributions of code, documentation, and pseudonymized performance data are welcome.

## Before you open a pull request

1. `pip install -e ".[dev]"` (Python 3.10 or later).
2. `pytest -q` passes.
3. `python scripts/boundary_check.py` passes. It blocks real-looking emails, phone numbers, account numbers, keys and tokens, and imports of private packages you list in `EAM_PRIVATE_PACKAGES`.
4. If you changed the org chart or telemetry models, run `python scripts/gen_schemas.py` and commit the regenerated schemas.

## Ground rules

- No code, prompts, configuration or records from any licensed or proprietary agent runtime. See `LICENSE-BOUNDARY.md`.
- No client, personal or confidential data, ever. Performance data is metadata only and pseudonymized (`data/README.md`).
- Rules should be enforceable in code or verifiable from telemetry. A rule that lives only in a prompt is a preference, not a control.
- Proposed changes to the charter template follow the charter's own amendment process: state the evidence, the change, and the metric that will show whether it helped.

## Licensing

By contributing you agree that code is licensed under MIT (`LICENSE`) and text under CC BY 4.0 (`LICENSE-TEXT.md`).
