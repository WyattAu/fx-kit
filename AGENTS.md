# AGENTS.md — fx-kit

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Currency revaluation per IAS 21: exact rational rates, closing-rate restatement of monetary items, unrealized gain/loss with the posting split. The foreign-exchange leg of the double-entry stack (statement-camt imports the facts; fx-kit restates them when currencies move). Registered 2026-10-24.

| Registry | |
|---|---|
| area | money |
| status | core |
| crates.io | `fx-kit` |
| site | https://fx-kit.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Contract, hard rules, known traps | `AGENTS.md` |
| Public API and core implementation | `src/lib.rs` |
| Ledger semantics | `tests/ledger.rs` |
| Property-based invariants | `tests/properties.rs` |
| Known regressions | `tests/properties.proptest-regressions` |
| Supply-chain audits | `supply-chain/audits.toml` |
| Release history | `CHANGELOG.md` |
