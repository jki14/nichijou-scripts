# Antigravity Startup Prompt

Copy and paste the prompt below into Antigravity (`agy` or Antigravity IDE) after opening `/Users/jki14/project/scripts/nichijou/genshin/simg`:

---

Read @[Agent Rules](AGENTS.md), @[Simulation Spec](SPEC.md), and @[Initial Team Profiles](data/profiles/initial_teams.yaml) thoroughly.

Work in **two phases** — do NOT start writing source files until I approve your Phase 1 plan.

### Phase 1: Architecture & Plan (Review Only)
Propose:
1. The exact `pyproject.toml` configuration (dependencies, `[tool.ruff]`, `[tool.ty]`, `[tool.pytest.ini_options]`; all tools and dependencies are pre-installed in the active `venv`) and Python 3.12+ package layout under `src/genshin_sim/`.
2. The strict Pydantic v2 (`extra="forbid"`) YAML schemas for:
   - `data/constants.yaml`
   - `data/characters/<char_id>.yaml`
   - `data/weapons/<weapon_id>.yaml`
   - `data/artifacts/<set_id>.yaml`
   - `data/rotations/<rotation_id>.yaml`
   - `data/profiles/<profile_file>.yaml`
3. The hook registry interface in `src/genshin_sim/mechanics/registry.py` so character kits, constellations, weapon passives, and 4pc artifact effects stay completely decoupled from the pure damage kernel.
4. The exact optimization algorithm design for `CRIT_HIG`, `CRIT_LOW` (including `InsufficientERRollBudgetError` when `r_er > 9` and anchored 18-CRIT 28th-roll weights), `SUPRE`, main-stat search, and multi-pass Team DPS coordination.
5. A concise checklist of missing game data (base stats, Lv.10/13 multipliers, passives, and community rotations) that you will need me to supply before simulating `team_profile_1` and `team_profile_2` (per the Zero Data Fabrication Policy).

### Phase 2: Core Engine Scaffold (After My Approval)
Once I approve Phase 1:
1. Scaffold the package, `data/constants.yaml` (using exact 5-star Lv.20 main stats and 85% expected substat rolls from `SPEC.md`), schemas, data loader, pure damage kernel, hook registry, all three substat allocators, main-stat optimizer, weapon benchmark runner, and CLI/Markdown report formatter.
2. Add comprehensive unit tests (`tests/unit/`) covering:
   - Lv.90 vs. Lv.110 DEF multiplier (`0.475`) and piecewise RES curve
   - ER% accounting across Character Self + Weapon + Artifacts (Set, Main, Sub)
   - Roll conservation (`27` baseline, `28` weight probes), main-stat exclusion, and per-piece roll caps
   - `InsufficientERRollBudgetError` in `CRIT_LOW` when `r_er > 9`
   - End-to-end synthetic team fixture tests validating `CRIT_HIG`, `CRIT_LOW`, `SUPRE`, 28th-roll substat weights, and weapon improvement rankings without fabricating real character data.
3. Run and pass all verification gates (in the active `venv`):
   - `ruff check src tests`
   - `ty check src tests`
   - `pytest -q`
