# DEBRIEF-math-erdos881

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed negative answer to Erdős Problem #881 (removing an infinite set from a minimal additive basis)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 4. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

Let A be a set of whole numbers that is an additive basis of order k, and minimal in the sense that removing any infinite subset leaves a set that is no longer a basis of order k. Must there be an infinite subset B of A such that A without B is a basis of order k + 1?

Source: https://www.erdosproblems.com/881 (posed: Erdős).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/881.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `6dcf353e5f4eafc3938dbedbb09c1f453cb7dbb4`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claim

**Max Guillabert (CRX) and C. Camelo (University of Warwick)**, using Claude models (Anthropic), as stated by the claimants, submitted 2026-12-03 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000121.

The claim is a set containing zero that is a basis of order 17 such that removing any infinite subset never leaves a basis of order 18. The Lean development covers order 17. The paper extends the answer to every order from 18 up by a dilation of the example; that extension is on paper, with two checks the claimants call independent. The claimants state that the construction, the argument and the Lean code were found and written by AI systems, and that Camelo checked an earlier note and the Lean files by hand on 3 December 2026. They also record an earlier forum post claiming a negative answer for every order from 2, which replies found to have gaps and which a later result at order 2 contradicts.

Artifacts, pinned:

- an arXiv preprint: arXiv:2612.07791 "Erdős Problem #881 has a negative answer at order 17" (published 2026-12, last revised not read)
- a public repository: github.com/max-otc/crx-erdos-881 at commit bd6644769b5e3418aa46d217088dfafccaaa08f7 (2026-12-07); licence present; terms not read; 24 Lean files; has a lakefile

Status on the problem page as of 2026-12-28: listed as open, with a Lean formalisation recorded; no proof claim counted.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.
4. **The formal statement reads a basis as sums of exactly k elements; the problem site reads at most k** (EG4): a named reader states whether the counterexample answers the problem under the site's definition as well, and signs or refuses

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos881.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
