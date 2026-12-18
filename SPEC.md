pral-micro project spec

Dec 18, 2026 · @Bendeguz

Overview and goals

pral-micro trains a from-scratch transformer policy that proves Analysis 1 theorems in Lean 4 by choosing one tactic at a time. It is the successor to pral-nano: the stack of Hilbert axioms plus MP becomes a Lean proof state, and the distribution over axioms becomes a distribution over tactics drawn from a small, restricted grammar.

| pral-nano | pral-micro |
| State: formula stack | State: Lean goals + local hypotheses (pretty-printed) |
| Action: one of k axiom schemas or MP | Action: a whitelisted tactic with arguments from the local context or small terms |
| Checker: hand-written | Checker: Lean 4 kernel via a REPL |
| Data: generated formulas | Data: synthetic Ana1-style theorems + expert iteration |

Goals, in order:

1. Formalize a core set of Ana1 theorems in Lean 4 using our own ε-N, ε-δ and supremum definitions, with Mathlib only for the ordered field ℝ.
2. Wrap Lean in a Python reset / step environment with timeouts, budgets and state caching.
3. Generate tens of thousands of training theorems synthetically and prove them inside the restricted action space.
4. Train a from-scratch transformer that outputs tactic strings, run best-first search with it, and improve it by expert iteration.
5. Report pass@k on held-out Ana1 theorems against non-learned baselines.

Scope and non-goals

In scope: Ana1 up to sequences and ε-δ limits of functions, a single-process Lean REPL, a model small enough to train on one consumer GPU.

Out of scope for pral-micro:

- Pretrained models, pretrained tokenizers or existing prover architectures (ReProver, ByT5 and similar). Everything in the policy is written by hand in PyTorch.
- Training on Mathlib traces. Mathlib proofs mostly teach lemma names, which do not transfer to our own definitions.
- Derivatives, integrals, series beyond simple examples, and anything past Analysis 1.
- Premise retrieval over a global lemma library. The policy only references local hypotheses and a short list of project lemmas it has itself proved (see Action space).

Repo layout and toolchain

Create the project with lake new pral-micro math (not lake init, which works in the current directory), then lake exe cache get and lake build. Pin the toolchain in lean-toolchain to the newest Lean release that both Mathlib and LeanInteract support on setup day, and never bump it mid-experiment. On 2026-12-18, Mathlib master was on leanprover/lean4:v4.38.0-rc1 and LeanInteract was at 0.11.6 (PyPI); prefer the last stable Lean tag over an rc.

pral-micro/
├── PralMicro/
│   ├── Defs.lean            # ConvergesTo, LimAt, IsSup, IsInf, ContinuousAt'
│   ├── Basic.lean           # abs and inequality facts (project lemma bank)
│   ├── Suprema.lean
│   ├── Sequences.lean
│   ├── Limits.lean
│   └── Eval/                # held-out theorems, statements only, never traced into training
├── env/
│   ├── lean_env.py          # reset / step over a persistent REPL
│   ├── action_filter.py     # parses tactics, enforces the whitelist
│   └── cache.py             # proof-state hashing and memo
├── gen/                     # synthetic theorem templates and scripted provers
├── model/                   # tokenizer, transformer, training loop (pure PyTorch)
├── search/                  # best-first search, expert iteration driver
├── data/                    # *.jsonl trajectories, versioned by round
├── eval/                    # pass@k scripts and baseline runners
├── lean-toolchain
├── lakefile.toml
└── README.md                # links back to pral-nano

Lean side: definitions and theorem set

All analysis notions are our own defs over Mathlib’s ℝ, so Mathlib’s Filter.Tendsto and sSup lemmas cannot close goals. Mathlib still supplies the field, order and |·| structure that linarith and positivity need.

namespace PralMicro

def ConvergesTo (a : ℕ → ℝ) (L : ℝ) : Prop :=
  ∀ ε > 0, ∃ N : ℕ, ∀ n ≥ N, |a n - L| < ε

def IsUpperBound (S : Set ℝ) (b : ℝ) : Prop := ∀ x ∈ S, x ≤ b

def IsSup (S : Set ℝ) (s : ℝ) : Prop :=
  IsUpperBound S s ∧ ∀ b, IsUpperBound S b → s ≤ b

def LimAt (f : ℝ → ℝ) (x₀ L : ℝ) : Prop :=
  ∀ ε > 0, ∃ δ > 0, ∀ x, 0 < |x - x₀| → |x - x₀| < δ → |f x - L| < ε

def ContAt (f : ℝ → ℝ) (x₀ : ℝ) : Prop :=
  ∀ ε > 0, ∃ δ > 0, ∀ x, |x - x₀| < δ → |f x - f x₀| < ε

end PralMicro

Completeness is taken as an axiom-style theorem (exists_isSup: every nonempty, bounded-above set has an IsSup), proved once by bridging to Mathlib’s sSup and then sealed so the policy never sees the bridge.

Theorem set, about 30 statements. Write every statement with sorry first, then fill the proofs by hand using only the whitelisted tactics, so each hand proof is also a valid trajectory.

| File | Theorems | Split |
| Basic.lean | abs_lt iff, triangle inequality, reverse triangle, abs of product, Archimedean (via Mathlib, sealed) | train (lemma bank) |
| Suprema.lean | uniqueness of sup, ε-characterization of sup, dual for inf, sup of a shifted set, sup of a scaled set | train: first three; eval: last two |
| Sequences.lean | constant sequence converges, uniqueness of limits, convergent implies bounded, sum law, scalar law, product law, squeeze, monotone convergence | train: first four; eval: scalar, product, squeeze, monotone |
| Limits.lean | LimAt of a constant and of id, sum law for LimAt, ContAt of linear maps, ContAt closed under sum and composition, sequential characterization (one direction) | train: first three; eval: rest |

The eval theorems live in PralMicro/Eval/ as statements only. Their hand proofs are kept in a separate, gitignored file so they never leak into training data.

Action space: restricted tactic grammar

An action is a full tactic string that action_filter.py parses against a fixed grammar before Lean ever sees it. Anything outside the grammar is rejected with reward −0.1 and no Lean call. This is pral-nano’s finite axiom set, generalized: a small set of heads, with arguments drawn only from the local context, a short project lemma bank, or a small term language.

| Group | Allowed heads | Argument rule |
| Introduction | intro, intros, constructor, left, right, exfalso | new names are fresh hₙ / xₙ, chosen by the env, not the model |
| Witnesses | use t, refine ⟨t, ?_⟩ | t from the term language below |
| Using hypotheses | exact h, apply h, specialize h t, obtain ⟨…⟩ := h, rcases h with … | h is a local hypothesis or a lemma-bank name |
| Intermediate facts | have h : P := by …, have h : P | P built from local terms; counts as a sub-goal |
| Unfolding | unfold ConvergesTo (and the other project defs), rw [h] | h local or lemma bank, one rewrite per step |
| Case splits | by_cases h : t ≤ s, rcases le_total t s | comparison of two local terms |
| Closers | linarith, nlinarith, positivity, norm_num, ring_nf | optional [h₁, h₂] from local context |

Term language for witnesses and have statements: local variables, numerals, + - * /, |·|, max, min, and ε / k for k ≤ 4. Typical witnesses are ε / 2, max N₁ N₂, min δ₁ δ₂.

Banned outright: exact?, apply?, aesop, simp with lemma arguments, simp_all, decide, omega on real goals, sorry, admit, native_decide, and any global Mathlib lemma name not in the bank.

The lemma bank starts with the theorems in Basic.lean. A theorem proved in the train split may be added to the bank for later rounds, so the policy learns to reuse its own results. Eval theorems are never added.

Environment

env/lean_env.py keeps one long-running Lean REPL (via LeanInteract) with PralMicro imported once, because a Mathlib import takes tens of seconds and several GB of RAM. Workers in a pool each own one REPL; restart a worker after a crash or every N thousand steps to bound memory growth.

Interface:

- reset(theorem_name) -> State: loads the statement, returns goals and hypotheses as pretty-printed text plus a state id.
- step(state_id, tactic) -> (State | Error, reward, done, info): runs the filter, then the tactic in Lean, from any earlier state id (needed for search, which branches).
- State holds the list of open goals; the policy acts on the first goal, matching pral-nano’s top-of-stack.

Limits per call: 5 s wall clock and maxHeartbeats 20000 per tactic; 64 tactics per proof attempt; depth 32. A timeout counts as an error.

Rewards, for RL experiments (expert iteration itself only needs success or failure):

| Event | Reward |
| Proof closed, no sorry, kernel-checked | +1 |
| Rejected by filter or Lean error | −0.1, state unchanged |
| Timeout | −0.1 |
| Any valid step | −0.01 (length penalty) |

Caching: hash each state by its normalized goal text (bound-variable names canonicalized). cache.py memoizes (state_hash, tactic) → result across all searches, and search skips states it has already expanded. Final proofs are re-checked from scratch by compiling a .lean file, so a cache bug cannot produce a fake proof.

Data

Target: 50k+ (state, tactic) pairs before the first serious training run, all inside the restricted action space. Hand-written Ana1 proofs give only a few hundred, so most data is generated.

Sources, in the order they come online:

1. Hand proofs of the train split (~300 pairs). Used as seeds and as a sanity check for the tracer.
2. Sub-goal splitting. Every have and every goal after constructor or intro in a successful proof becomes its own theorem. This roughly triples each source.
3. Synthetic templates in gen/, each a parameterized statement family with a scripted prover:
   - Inequality chains: given |a - b| < ε/k hypotheses, prove a bound on a sum or difference.
   - Concrete sequences: ConvergesTo (fun n => c / (n+1) + d) d for random c, d.
   - Limit-law combinations: from ConvergesTo a L and ConvergesTo b M, prove convergence of p*a + q*b for numerals p, q.
   - Sup/inf facts on explicit sets such as {x | x < c} or shifted and scaled copies.
   - ε-δ continuity of linear and affine maps with random coefficients.
4. Brute-force search. For templates without a scripted prover, run breadth-first search over the grammar with a uniform policy and a depth limit of 6. Keep every proof found.
5. Expert iteration (main loop): train the policy, run best-first search on all unsolved train theorems, add the new proofs, retrain. Stop when a round adds under 2% new solved theorems.

Trajectory record (data/round_k.jsonl): theorem id, source, state text, tactic, next-state text or error, depth, and whether the step lies on the final proof. Only on-proof steps are used for supervised training; error steps are kept for later negative-sample experiments.

Leak control: before a template enters the generator, compare its normalized statements against every eval theorem and drop near-duplicates (same quantifier shape and same operator set). The eval theorems’ hand proofs never enter any data file.

Model

The policy is an encoder-decoder transformer written from scratch in PyTorch: own attention, positional encoding, tokenizer and training loop, no pretrained weights. It reads the first goal with its hypotheses and writes one tactic string token by token.

- Tokenizer: character-level over the Unicode set seen in states (about 200 symbols), plus special tokens for <goal>, <hyp>, <sep>, <eos>. Move to a self-trained BPE only if sequence length becomes the bottleneck.
- Name canonicalization: before encoding, rename hypotheses and variables to h0, h1, … and x0, x1, … in order of appearance, and map back after decoding. This removes a large source of spurious variation.
- Size, first version: 6 encoder + 6 decoder layers, d_model 384, 6 heads, context 1024 characters in, 128 out (about 25M parameters). Trainable on one consumer GPU.
- Constrained decoding: mask the decoder so it can only emit strings the grammar accepts, and only hypothesis names that exist in the state. Invalid actions then become impossible by construction, as they were in pral-nano.
- Value head (optional, round 2+): a scalar head on the encoder that predicts whether the state is provable within the budget, trained on search outcomes. Used to rank states in search.
- Training: cross-entropy on on-proof steps, AdamW, cosine schedule, dropout 0.1. Each expert-iteration round trains from the previous checkpoint on all data so far.

Search and evaluation

Search. Best-first search over proof states. At each expansion, sample 8 tactics from the policy (beam or temperature sampling), run them, and push valid children onto a priority queue scored by the sum of tactic log-probabilities (plus the value head once it exists). Budget per theorem: 512 tactic calls or 120 s, whichever comes first. A proof found is re-checked by compiling it as a standalone file.

Metric. pass@k on the held-out eval theorems: the share proved within k independent search attempts, reported for k = 1, 8 and 32, with the budget fixed. Also report the share of synthetic held-out templates proved, as an in-distribution check.

Baselines, run with the same budget and the same grammar:

| Baseline | What it tells us |
| Closers only (linarith, nlinarith, positivity on the raw goal) | how much the theorems need structure at all |
| Uniform random policy + best-first search | how much the learned policy adds over search alone |
| Hand-coded heuristic (intro everything, unfold, use ε/2, close) | whether learning beats a scripted Ana1 strategy |
| aesop with the bank lemmas, outside the restricted grammar | a rough ceiling for an off-the-shelf tool |

The policy has to beat the first three to count as a result. Eval runs only at the end of each expert-iteration round, never during tuning.

Milestones and open questions

[embedded content: pral-micro roadmap · 6 phases, 6 gates]

Each phase ends only when its gate passes; phase 6 repeats until a round adds under 2% new solved theorems. No dates are set yet: phase 2 (hand proofs under the whitelist) is the hardest to estimate, especially monotone convergence and the product law.

Open questions:

- [ ] Which Ana1 script are the theorems taken from, and should statement wording follow it exactly?
- [ ] Is a single consumer GPU the compute budget, or is there access to more?
- [ ] Should the lemma bank grow with proved train theorems (closer to how a student works) or stay fixed (cleaner comparison)?
- [ ] Is a pure RL fine-tune (policy gradient on search outcomes, as in pral-nano) wanted as a phase 7, or is expert iteration enough?
