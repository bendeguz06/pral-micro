# AGENTS.md — pral-micro

Guidance for coding agents working in this repo. The full design is in the project spec ([pral-micro project spec](https://claude.ai/artifact/HGaCFmDPWU2PMhZN1jxFC6)). If this file and the spec disagree, the spec wins.

## What this project is

pral-micro is the successor to pral-nano. A from-scratch transformer policy proves Analysis 1 theorems in Lean 4 by picking one tactic at a time. Proof states are Lean goals and hypotheses. Actions are tactic strings from a restricted grammar. The checker is the Lean kernel.

## Hard rules (do not break these)

1. **No pretrained anything.** No pretrained weights, tokenizers, or existing prover architectures (ReProver, ByT5, HF `transformers` models, etc.). The policy is hand-written PyTorch: attention, positional encoding, tokenizer and training loop. `torch` itself is fine.
2. **Our own definitions only.** `ConvergesTo`, `IsSup`, `IsInf`, `LimAt`, `ContAt` live in `PralMicro/Defs.lean`. Do not restate theorems in terms of Mathlib's `Filter.Tendsto`, `sSup`, `Continuous`, etc. Mathlib is used for ℝ's field/order/abs structure only.
3. **Restricted action space.** Every proof in `PralMicro/` (except the sealed bridge lemmas in `Basic.lean`) must use only whitelisted tactics: see `env/action_filter.py`, which is the source of truth. Never use `exact?`, `apply?`, `aesop`, `simp` with lemma args, `simp_all`, `decide`, `native_decide`, `sorry`, `admit`, or global Mathlib lemma names outside the bank.
4. **Eval set stays clean.** `PralMicro/Eval/` holds statements only. Never write their proofs into the repo, never trace them into `data/`, never add them to the lemma bank, never tune on them. Synthetic templates must pass the near-duplicate check against Eval before use.
5. **Toolchain is pinned.** Do not change `lean-toolchain`, the Mathlib rev in `lakefile.toml`, or the `lean-interact` version without being asked. A bump invalidates cached states and data.

## Layout

```
PralMicro/Defs.lean        project definitions (ε-N, ε-δ, sup/inf)
PralMicro/Basic.lean       abs/inequality lemma bank, sealed bridges (completeness, Archimedean)
PralMicro/Suprema.lean     train-split theorems
PralMicro/Sequences.lean
PralMicro/Limits.lean
PralMicro/Eval/            held-out statements only
env/lean_env.py            reset/step over a persistent REPL
env/action_filter.py       tactic grammar + whitelist
env/cache.py               state hashing and (state, tactic) memo
gen/                       synthetic theorem templates and scripted provers
model/                     tokenizer, transformer, training
search/                    best-first search, expert iteration driver
data/round_k.jsonl         trajectories per expert-iteration round
eval/                      pass@k and baseline runners
```

## Commands

```
lake exe cache get        # fetch Mathlib build cache (after clone or toolchain change)
lake build                # must pass with zero errors before any commit touching .lean files
python -m pytest env/     # environment and filter tests
python -m eval.run --k 1,8,32   # only at the end of an expert-iteration round
```

Check for stray `sorry` before committing Lean changes: `grep -rn "sorry" PralMicro/ --include=*.lean | grep -v "PralMicro/Eval/"` must print nothing.

## Environment conventions

- One long-running REPL per worker; importing Mathlib takes tens of seconds and several GB RAM. Never spawn a fresh Lean process per tactic.
- Per-tactic limits: 5 s wall clock, `maxHeartbeats 20000`. Per attempt: 64 tactics, depth 32.
- `step` works from any earlier state id (search branches). The policy acts on the first goal.
- Fresh hypothesis/variable names are chosen by the env, never by the model.
- A found proof only counts after it is re-checked by compiling a standalone `.lean` file.
- Rewards: +1 closed proof, −0.1 filter reject / Lean error / timeout, −0.01 per valid step.

## Model conventions

- Character-level tokenizer; canonicalize names to `h0, h1, …` / `x0, x1, …` before encoding.
- Decoding is grammar-constrained: the model must not be able to emit a tactic the filter rejects.
- Train only on on-proof steps; keep error steps in the data files for later experiments.
- Each round trains from the previous checkpoint on all data so far.

## Data conventions

- Trajectory record fields: `theorem_id, source, state, tactic, next_state | error, depth, on_proof`.
- `source` is one of `hand`, `subgoal`, `template:<name>`, `bfs`, `expert_iter:<round>`.
- Never overwrite an earlier round's file; write a new `round_k.jsonl`.

## When writing Lean proofs

- Write statements with `sorry` first, then fill in proofs with whitelisted tactics only, so each hand proof is also a valid trajectory.
- Prefer small explicit steps (`intro`, `unfold`, `obtain`, `use ε / 2`, `specialize`, `linarith`) over clever one-liners; these proofs are training data.
- Project lemmas proved in the train split may be added to the bank in `env/action_filter.py`.

## Before you finish a change

- `lake build` passes, no stray `sorry`, filter tests pass.
- No new dependency on a pretrained model or a Mathlib analysis notion.
- Nothing from `PralMicro/Eval/` leaked into `data/`, `gen/`, or the lemma bank.
