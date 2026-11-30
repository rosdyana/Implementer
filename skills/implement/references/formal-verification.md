# Formal verification reference

The main model reads this when building the delegation prompt and copies only the relevant rows into the implementer's Verification section.

## Core rule
A zero exit code alone is not a pass. Every T2 check has three parts: the strict command, an assumption audit, and a diff scan. Pass only when all three agree and the number of verified obligations / harnesses is not lower than on the base branch. Timeout or "unknown" is a fail.

## Tiers
- **T0 (always):** the repo's own build, typecheck, test and lint scripts.
- **T1 (when present):** strict typing on changed files (`tsc --noEmit` with `strict`, `mypy --strict`, `pyright` strict); property tests (Hypothesis, fast-check, proptest, QuickCheck) with a fixed seed and example counts not below base; contracts (icontract, deal) checked with CrossHair under a time limit.
- **T2 (only if the repo already uses the tool; detect by the signals below, never install):** run the strict form, the assumption audit, and diff the bounds against base.

Only T2 may be reported as "formally verified". T0/T1 must be reported as "not formally verified".

## T2 tools
Rows marked † are from memory or have unconfirmed flags: verify against the tool's `--help` before relying on them.

| Tool | Signals | Strict command / pass | Assumption audit | Escape hatches |
|---|---|---|---|---|
| Dafny | `*.dfy`, `dfyconfig.toml` | `dafny verify --warn-contradictory-assumptions <files>`; exit ≠ 0 on error, treat warnings as fail | `dafny audit`† | `assume`, `{:axiom}`, `{:verify false}`, bodiless lemma/method, `{:extern}`, `requires false` |
| Lean 4 | `lakefile.lean`/`.toml`, `lean-toolchain`, `*.lean` | `lake build` (passes with `sorry`, so also audit) | scratch file with `#print axioms <thm>`; only `propext`, `Classical.choice`, `Quot.sound` allowed (catches `sorryAx`, `native_decide`) | `sorry`, `axiom`, `native_decide`, `implemented_by`, `@[extern]`, `opaque`, `debug.skipKernelTC` |
| Coq/Rocq | `_CoqProject`, dune `(coq.theory)`/`(rocq.theory)`, `*.v` | `dune build` / `make` | `Print Assumptions <thm>` + `coqchk`/`rocqchk` on `.vo` | `Admitted`, `admit`, `Axiom`, `Parameter`, `Unset Guard Checking`, `Unset Universe Checking` |
| Isabelle† | `ROOT`, `*.thy` | `isabelle build -D .` | `quick_and_dirty` must stay off | `sorry`, `oops`, `axiomatization`, `quick_and_dirty` |
| Agda | `*.agda`, `*.agda-lib` | `agda --safe File.agda` | `--safe` rejects postulates | `postulate`, `{-# TERMINATING #-}`, `--type-in-type`, `--no-termination-check` |
| F*† | `*.fst`, `*.fsti` | `fstar.exe X.fst` | — | `admit()`, `assume val`, `assume`, `--admit_smt_queries true`, `--lax` |
| Why3† | `*.mlw`, `why3session.xml` | `why3 replay -L . <dir>` | — | `axiom`, bodiless `val`, edited session file |
| Verus | `verus!{}`, `vstd` dep | `verus <crate root> --no-cheating`; "N verified, 0 errors" | `--no-cheating` rejects assume-like constructs | `assume(`, `admit(`, `#[verifier::external_body]`, `axiom fn`, `assume_specification`, `#[verifier::assume_termination]`, new `#[verus::trusted]` |
| Kani | `#[kani::proof]`, `[package.metadata.kani]` | `cargo kani`; `VERIFICATION:- SUCCESSFUL` + exit code | report unwind bounds; `kani::cover!` for vacuity | low `#[kani::unwind(n)]`/`--default-unwind`, `--no-unwinding-assertions`, `kani::assume(` |
| Prusti | `prusti-contracts` dep, `Prusti.toml` | `cargo prusti` | — | `#[trusted]`, `prusti_assume!`, `body_invariant!(false)` |
| Creusot | `creusot-contracts` dep | `cargo creusot` then `cargo creusot prove` | — | `#[trusted]`, trusted `proof_assert!` |
| CBMC | `cbmc-proofs/`, `__CPROVER_*` | `cbmc h.c --unwind N`; `VERIFICATION SUCCESSFUL` | unwinding assertions on (default since v6) | `--no-unwinding-assertions`, `--no-standard-checks`, low `--unwind`, `__CPROVER_assume` |
| ESBMC† | `__ESBMC_*` | `esbmc f.c --unwind N` | — | `--no-unwinding-assertions`, `__ESBMC_assume` |
| Frama-C | ACSL `/*@ ... @*/`, `.frama-c/` | `frama-c -wp -wp-rte f.c -then -report -report-unclassified-unknown ERROR` (plain run can exit 0 after "Proving failed") | — | `admit` clauses, `assumes`, `axiomatic`, `-wp-prop` that skips goals |
| SPARK | `*.gpr`, `pragma SPARK_Mode` | `gnatprove -P p.gpr --mode=all --level=2 --checks-as-errors=on --report=fail` | — | `pragma Assume`, `pragma Annotate (GNATprove, ...)`, `SPARK_Mode => Off` |
| TLA+ (TLC) | `*.tla` + `*.cfg` | `java -cp tla2tools.jar tlc2.TLC -workers auto Spec`; exit 0 ok, 10–13 violation† | diff `.cfg` constants vs base | shrunk `CONSTANTS`, removed `INVARIANT`/`PROPERTY`, added `CONSTRAINT`, symmetry sets |
| Apalache | same | `apalache-mc check --length=N Spec.tla`; exit 12 = violation† | diff `--length` vs base | small `--length`, removed `--inv`, `ASSUME` |
| Alloy† | `*.als` | `java -jar alloy.jar exec` (6.x) | diff scopes vs base | small `for N`, `fact` that excludes the counterexample |
| P | `*.pproj`, `*.p` | `p compile && p check -tc <tc> -s 1000` | — | low `-s`, removed test cases |
| Liquid Haskell | `{-@ ... @-}`, liquidhaskell plugin | `cabal build` with plugin | — | `assume`, `ignore`, `lazy`, `--trust-sizes` |
| OpenJML/KeY† | `//@ requires` | `openjml --esc -progress Foo.java` | — | `//@ assume`, `skipesc`, `helper` |
| Nagini† | `nagini_contracts` imports | `nagini file.py` | — | `Assume(`, `@ContractOnly` |
| CrossHair | `crosshair-tool` dep, icontract/deal | `crosshair check --analysis_kind=icontract,deal mod` (searches counterexamples, does not prove; check output yourself) | — | low timeouts |
| Z3/SMT | `z3-solver` dep, `*.smt2` | `z3 f.smt2`; read `sat`/`unsat` | — | removed assertions, `:timeout`, treating `unknown` as pass |

TS/JS has no mainstream code model checker: use fast-check model-based tests (`fc.commands` + `modelRun`) as the T1 stand-in, or TLA+/Quint for designs.

## Diff checks (implementer and reviewer both run these)
1. **Escape-hatch tokens on added lines.** Example: `git diff -U0 | grep -E '^\+' | grep -nE 'sorry|admit|Admitted|assume|axiom|native_decide|\{:verify false\}|external_body|kani::assume|__CPROVER_assume|pragma Assume|@ts-ignore|@ts-expect-error|as unknown as|# type: ignore|suppress_health_check|deal\.disable|@skip|\.skip\(|#\[ignore\]'`
2. **Weakened config or commands:** lakefile/ROOT options, TLC `.cfg` constants or removed `INVARIANT` lines, Kani/CBMC unwind flags, tsconfig/mypy/pyright strictness or new `exclude` entries, CI workflows, Makefiles, package scripts.
3. **Deleted specs:** removed `ensures`/`requires`, invariants, theorems, harnesses or property tests; lowered `max_examples`/`numRuns`.

T1 escape hatches also include `any`, `cast(`, `Any`.

## Vacuity checks
- Kani: `kani::cover!` reachable.
- Dafny: no contradictory-assumption warnings.
- Hypothesis: health checks not suppressed.
- Optional: confirm the spec rejects a deliberately wrong mutant (write it in the temp directory, never in the repo).

## Sources
- Vericoding benchmark: https://arxiv.org/html/2509.22908v1
- DafnyBench: https://arxiv.org/html/2406.08467v1
- Clover: https://arxiv.org/abs/2310.17807
- nl2postcond: https://arxiv.org/html/2406.09757v2
- Lean axioms: https://lean-lang.org/doc/reference/latest/Axioms/
- Verus trusted base: https://verus-lang.github.io/verus/guide/tcb.html
- Dafny proof dependencies: https://dafny.org/blog/2023/10/27/proof-dependencies/
- Kani attributes: https://model-checking.github.io/kani/reference/attributes.html
- SPARK command line: https://docs.adacore.com/spark2014-docs/html/ug/en/appendix/command_line_invocation.html
- Agda safe mode: https://agda.readthedocs.io/en/stable/language/safe-agda.html
- CrossHair contracts: https://crosshair.readthedocs.io/en/latest/contracts.html
- fast-check model-based testing: https://fast-check.dev/docs/advanced/model-based-testing/
