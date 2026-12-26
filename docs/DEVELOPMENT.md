# Research development workflow

## Local checks

Netra has a lightweight Python interface test suite. Install the repository's needed tools locally and run the available checks. For the initial test suite:

```bash
python -m pip install ruff==0.11.13 pytest==8.4.2
python -m ruff check --select E9,F63,F7,F82 .
python -m pytest -q
```

The other early-stage modules focus on Markdown and secret scanning. Each repository manages its own workflow; use the template in this repository to start a new one.

## CI scope

- GitHub-hosted standard Linux runners; small jobs with read-only tokens, pinned checkout actions and timeouts.
- Gitleaks open-source CLI checks Git history. Findings are redacted in logs. A clean check is not a guarantee of security.
- Markdownlint gradually enforces basic Markdown structure without restyling research notes.
- Dependabot proposes weekly GitHub Actions updates and Python dependency updates where a manifest exists.
- Netra tests interface contracts with mock models, not model quality or GPU training.

Review changes via pull requests and keep branch history clean. Do not enable paid scanning, large runners, or other metered products without approval. For private repositories on GitHub Free, use the documented review workflow where server-side required checks and branch protection are unavailable.

## Reproducibility

For each experiment record a hypothesis, dataset version and license, configuration, environment, seed, metric, baseline, result and limitations. Keep personal data and model artifacts outside Git unless explicitly approved and appropriately licensed.
