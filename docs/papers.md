# Papers

The research artifacts live WITH their data in the origin deployment's repository
(meerkat) — a paper belongs next to the experiments and tapes that produced its numbers.
This page is the index.

## Paper 1 — Causal self-tagging ("the system that knows what it caused")

**Status: drafted; the earlier A/B on origin data was withdrawn ([CLAIMS.md](../CLAIMS.md) §2).** An anticipatory actuator poisons
its own world model: acting on a prediction manufactures the evidence that confirms it.
The paper derives the confounding surface entirely from the world graph (an actuator
confounds exactly the learned roles its state projects onto — no per-device code) and
gates world-model learning by `1 − echo·surface`.

The earlier A/B result from the origin deployment was withdrawn in December 2026
([CLAIMS.md](../CLAIMS.md) §2). The mechanism is ordinary graph + echo
accounting (no Belavkin path required) and ships in this library as
`umwelt.learning.confounding` + `umwelt.learning.learning_router`
(mechanism smoke: `proofs/`; see CLAIMS.md).

Draft: the origin repository, `docs/papers/paper1-causal-self-tagging.md`.

## Papers 2–4 — owed

The origin's `docs/WHITEPAPERS.md` tracks three further candidates (the estimator-ladder
methodology with its negative result; gauge-tracked fibers / provable non-training; the
geometric-phase process-time decision demo). Each is listed there with its evidence
status; none is claimed here until its gate is paid. The provable-non-training
candidate's mechanism gate is now PAID in this repo (empty-diff certificate pinned
end-to-end incl. the git leg — `tests/test_field_gauge_node.py`, theory in
`docs/GAUGE.md`); the paper itself remains owed. A natural synthetic home for the
path-topology demo is the gridworld fog example — honestly labeled as such.
