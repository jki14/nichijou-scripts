# AGENTS.md

## Mission & Primary Metric
Build and maintain a deterministic, high-maintainability **Genshin Impact Team Damage Simulator**.
- **Top-priority optimization & reporting metric:** **Team DPS** (`Total Team Rotation Damage / Rotation Duration`).
- **Core use cases:** (1) Optimal artifact main stat & substat allocation, (2) Normalized marginal artifact substat weights (`+1` roll relative to `+1` CRIT roll), and (3) Expected Team DPS improvements across candidate weapons.

## Authoritative References
- Full technical & math specification: @[Simulation Spec](SPEC.md)
- Initial team profiles (data only): @[Initial Team Profiles](data/profiles/initial_teams.yaml)

## Architecture & Maintainability Invariants
1. **Strict Separation of Concerns:**
   - Static game data (characters, weapons, artifact sets, constants, rotations, team profiles) MUST live in declarative YAML under `data/`. Never hardcode character stats, multipliers, or team setups in `src/`.
   - Dynamic mechanics (character passives, constellations, weapon passives, artifact 4pc effects) MUST be registered via explicit typed hooks in `src/genshin_sim/mechanics/` rather than inline `if character == "..."` branches inside the damage kernel.
   - The combat damage kernel (`src/genshin_sim/mechanics/damage.py`) MUST be pure, deterministic, and stateless.
2. **Strict Typing & Schema Validation:**
   - Stack: Python 3.12+, Pydantic v2 (`extra="forbid"` on all schemas), NumPy, pytest, ty, ruff (all tools and dependencies are pre-installed in the active `venv`).
   - All numeric calculations MUST use `float64`; round only at the presentation/reporting layer.
3. **Zero Data Fabrication Policy:**
   - Never invent or guess base stats, talent multipliers, constellation effects, weapon passives, artifact effects, or community rotations from memory.
   - Every entry in `data/` MUST include a `source` field (official wiki / in-game values / verified KQM TCL). If required game data for a character, weapon, set, or rotation is missing, stop and request the data from the user (or create a clearly marked `TODO` stub that fails validation).
4. **Global Domain Invariants (Never Violate):**
   - Characters & weapons are always **Lv. 90/90**; talents are always **maxed** (Lv. 10 base, or Lv. 13 when boosted by Constellations).
   - Default enemy is **Lv. 110** with **10% All RES**.
   - Baseline artifact substat budget (Free Sub Hits) is **27 rolls** for `CRIT_HIG` and `SUPRE`, and **27–29 rolls** for `CRIT_LOW` (`r_er + 3 * ceil((27 - r_er) / 3)`), at **85% of max 5-star roll value**.
   - Profile `er_requirement_pct` is ALWAYS the total character ER% target met by the sum of **Character Self + Weapon + Artifacts (Set, Main, and Sub)**.
   - If meeting `er_requirement_pct` exceeds the ER% substat roll budget (`r_er > min(27, max_rolls(ER_PCT))`) across all valid main stat options, raise `InsufficientERRollBudgetError` — never silently clamp or relax ER%.
   - Weapon comparisons MUST re-optimize main stats and substats independently for each candidate weapon under the same profile `er_requirement_pct`.

## Workflow Protocol
1. Before implementing a new module or mechanic, summarize the planned files, interfaces, and test cases.
2. Write or update unit + golden tests alongside every formula or optimizer change.
3. Never weaken assertions or alter golden reference outputs to make failing tests pass.

## Verification Commands
Run all checks inside the active `venv` after every code or schema change and resolve all failures before completing a task:
- `ruff check src tests`
- `ty check src tests`
- `pytest -q`
