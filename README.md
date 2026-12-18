# pral-micro

A from-scratch transformer policy that proves Analysis 1 theorems in Lean 4, one whitelisted tactic at a time. Successor to pral-nano.

See [SPEC.md](SPEC.md) for the full project spec.

## Toolchain

Pinned to `leanprover/lean4:v4.35.0` with Mathlib `v4.35.0`: the newest stable Lean that both Mathlib and LeanInteract 0.11.6 (REPL v1.3.19, builds up to v4.36.0-rc1) support as of 2026-12-18. Do not bump mid-experiment.

```sh
lake exe cache get
lake build
```

Python environment (LeanInteract, used by `env/`):

```sh
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```
