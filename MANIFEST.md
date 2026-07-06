# Scoreboard pre-registration MANIFEST

> Freeze-time pre-registration for the CoverageUnlocked Foundry denial-overturn predictor.
> Frozen config `v1-backbone-only` (`config_hash 4ee68f2d472c6e0b`, pure-JS deterministic, model string "none" — zero LLM in the scoring path), git tag `foundry-predictor-freeze-v1`.
> These three documents (model card, Gate-0 pre-registration, scoring methodology) lock the model, the pass/fail bars, and the scoring rules BEFORE any Gate-0 (2026-07-08..07-31) outcome is known.
> Monthly PREDICTIONS are hashed separately the month they are produced (see methodology.md §7): the 7/8..7/31 cohort does not exist at freeze, so per DECISION.md it is not emitted-at-freeze and is not in this bundle. Only hashes are ever published; predictions stay private until scored.
> Reproduce: `node foundry/scoreboard/hash-bundle.mjs --spec foundry/scoreboard/manifest-spec.json`.

| # | Artifact | sha256 | bytes |
|---|---|---|---|
| 1 | `model-card.md` | `628049d8caada682f5b554e413550d3d22578b7e12470a5330ea3ceabe99eeec` | 6921 |
| 2 | `gate-0-preregistration.md` | `94e86ca5ac2d78702b20d56c5ba69701b53f3d933082e8a84959780b137ae1ee` | 4697 |
| 3 | `methodology.md` | `c371cc3873f6dc9f37718ffe58bc474f4e2b2c43e1e474cdf041aac1eb5f47c9` | 10829 |

**Manifest hash (sha256 over the ordered artifact list):** `2e1b9907ef539027d73c4a7571305b09bf8757813a4c4ca6fe922dfb5ebfd769`
