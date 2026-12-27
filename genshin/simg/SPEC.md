# Genshin Impact Team Damage Simulation Specification

## 1. Repository Architecture (Maintainability-First)

```text
simg/
├── AGENTS.md
├── SPEC.md
├── BOOTSTRAP_PROMPT.md
├── pyproject.toml
├── data/
│   ├── constants.yaml                # Lv.20 main stats, 85% substat rolls, level multipliers
│   ├── characters/<char_id>.yaml     # Base stats, ascension, Lv.10/13 talent MVs, constellations
│   ├── weapons/<weapon_id>.yaml      # Lv.90 Base ATK, secondary stat, R1–R5 passive params
│   ├── artifacts/<set_id>.yaml       # 2pc/4pc effect parameters
│   ├── rotations/<rotation_id>.yaml  # Community rotation sequence, hit counts, buff windows, duration
│   └── profiles/<profile_file>.yaml  # Standalone team profiles & weapon benchmark lists
├── src/genshin_sim/
│   ├── models/                       # Strict Pydantic v2 schemas (Character, Weapon, Build, Team, Rotation)
│   ├── data_loader.py                # YAML loader + cross-reference integrity validator
│   ├── mechanics/
│   │   ├── damage.py                 # Pure Genshin damage & reaction formulas
│   │   ├── registry.py               # Hook registry for character/weapon/artifact passives & buffs
│   │   └── simulator.py              # Executes a rotation and aggregates per-character & Team DPS
│   ├── optimizer/
│   │   ├── constraints.py            # ER% budget solver, main-stat exclusion, per-piece roll caps
│   │   ├── allocators.py             # CRIT_HIG, CRIT_LOW, SUPRE solvers
│   │   ├── main_stats.py             # Main-stat candidate generator & joint selector
│   │   ├── team_optimizer.py         # Multi-pass team coordination for stat-scaling buffers
│   │   └── weights.py                # 28th-roll marginal % Team DPS weight calculator
│   ├── benchmarks/
│   │   └── weapons.py                # Weapon comparison runner (re-optimizes each weapon fairly)
│   └── reporting/
│       └── formatters.py             # Markdown, CSV, and JSON output renderers
└── tests/
    ├── unit/                         # Formula checks, ER errors, roll conservation, mode invariants
    └── golden/                       # Hand-verified single-hit & full-rotation reference tests
```

---

## 2. Global Simulation Constants & Assumptions

### 2.1 Character, Weapon & Talent Defaults
- **Character Level:** Always **Lv. 90** (Ascension 6, 90/90).
- **Weapon Level:** Always **Lv. 90** (Ascension 6, 90/90).
- **Talent Levels:** Always **maxed** according to Constellation level:
  - Base maxed talent level = **Lv. 10** (Normal Attack, Elemental Skill, Elemental Burst).
  - Constellation talent boosts (+3 levels -> **Lv. 13**, or passive +1 where applicable) MUST be declared per character in `data/characters/<char_id>.yaml` (e.g., `c3_boosts: burst`, `c5_boosts: skill`, or `c3_boosts: normal_attack`), never hardcoded globally.

### 2.2 Target Enemy Baseline
- **Enemy Level:** `L_enemy = 110`
- **Base Resistance:** `RES_base = 0.10` (10% to all Elemental types and Physical).
- **DEF Multiplier** (with `L_char = 90`, `L_enemy = 110`):
  ```text
  DEF_mult = (L_char + 100) / ((L_char + 100) + (L_enemy + 100) * (1 - DEF_shred) * (1 - DEF_ignore))
           = 190 / (190 + 210 * (1 - DEF_shred) * (1 - DEF_ignore))
  ```
  *(Reference check: with 0% DEF shred and 0% DEF ignore, `DEF_mult = 190 / 400 = 0.475`.)*
- **RES Multiplier** (where `RES = RES_base - RES_shred`):
  - If `RES < 0`: `1 - RES / 2`
  - If `0 <= RES < 0.75`: `1 - RES`
  - If `RES >= 0.75`: `1 / (4 * RES + 1)`

### 2.3 Artifact Constants (5-Star, Lv. 20)
All values are loaded from `data/constants.yaml`.

**Fixed Main Stats:**
- Flower: `FLAT_HP = 4780`
- Plume: `FLAT_ATK = 311`

**Variable Main Stats (Candidate Pool):**
- Sands: `HP% (46.6%)`, `ATK% (46.6%)`, `DEF% (58.3%)`, `EM (186.5)`, `ER% (51.8%)`
- Goblet: `HP% (46.6%)`, `ATK% (46.6%)`, `DEF% (58.3%)`, `EM (186.5)`, `ELEMENTAL_DMG% (46.6%)`, `PHYSICAL_DMG% (58.3%)`
- Circlet: `HP% (46.6%)`, `ATK% (46.6%)`, `DEF% (58.3%)`, `EM (186.5)`, `CRIT_RATE (31.1%)`, `CRIT_DMG (62.2%)`, `HEALING_BONUS (35.9%)`

**Substat Roll Values (85% of Max 5-Star Roll):**
Genshin 5-star substat tiers are `{0.7, 0.8, 0.9, 1.0} * max_roll`, giving an exact expected mean of `0.85 * max_roll`:

| Substat Key | Max 5-Star Roll | 85% Expected Roll (`roll_value`) |
| :--- | ---: | ---: |
| `HP_PCT` | `5.83%` | `4.9555%` (`0.049555`) |
| `ATK_PCT` | `5.83%` | `4.9555%` (`0.049555`) |
| `DEF_PCT` | `7.29%` | `6.1965%` (`0.061965`) |
| `FLAT_HP` | `298.75` | `253.9375` |
| `FLAT_ATK` | `19.45` | `16.5325` |
| `FLAT_DEF` | `23.15` | `19.6775` |
| `EM` | `23.31` | `19.8135` |
| `ER_PCT` | `6.48%` | `5.5080%` (`0.055080`) |
| `CRIT_RATE` | `3.89%` | `3.3065%` (`0.033065`) |
| `CRIT_DMG` | `7.77%` | `6.6045%` (`0.066045`) |

---

## 3. Combat & Rotation Model

### 3.1 Primary Metric
```text
Team_DPS = (Sum over all 4 team members of Total_Rotation_Damage_i) / Rotation_Duration_Seconds
```
All optimization decisions (main stats, substat splits, support builds, weapon rankings, and marginal substat weights) are evaluated strictly against **Team DPS** (never isolated personal damage).

### 3.2 Damage Formula Kernel
For each damage instance `k` in a rotation:
```text
Base_DMG        = (Scaling_Stat * Talent_Multiplier) + Additive_Reaction_Bonus + Flat_DMG_Bonus
DMG_Mult        = 1 + All_Applicable_DMG_Bonus - Enemy_DMG_Reduction
CRIT_Rate_Eff   = clamp(CRIT_Rate, 0.0, 1.0)
CRIT_Mult       = 1 + CRIT_Rate_Eff * CRIT_DMG
Amp_Mult        = Base_Amp_Mult * (1 + (2.78 * EM) / (EM + 1400) + Reaction_DMG_Bonus)   [if Vaporize/Melt, else 1.0]
Instance_DMG_k  = Base_DMG * DMG_Mult * CRIT_Mult * Amp_Mult * DEF_Mult * RES_Mult
```
- Transformative reactions (Swirl, Electro-Charged, Hyperbloom, Overload, or specialized kit reactions) MUST be modeled with their exact Lv. 90 base multipliers, EM formula, RES multiplier, and character-specific mechanics in `mechanics/damage.py`.
- Buff timing: Rotation events specify active buffs (both snapshotted and dynamic) and stack counts at the time of each hit.

### 3.3 Community Rotations
- Each team profile references a declarative rotation file (`data/rotations/<rotation_id>.yaml`) representing the **most widely recognized community action sequence** for that team.
- Each rotation file MUST document:
  - `duration_s`: Total rotation cycle length in seconds.
  - `source`: Citation/reference for the community rotation.
  - `sequence`: Ordered action events with `actor`, `action_id`, `hit_counts`, `triggers_reaction`, `active_buffs`, and `buff_events` (e.g., Noblesse 12s window, Tenacity 3s refresh, Favonius proc checks).

---

## 4. ER% Semantics, Main Stats & Substat Simulation Rules

### 4.1 ER% Requirement Semantics
- Each character entry in a team profile specifies `er_requirement_pct` (e.g., `148.8`, `190.5`, `263.2`, or `0.0`).
- **Rule:** `er_requirement_pct` is ALWAYS the **total stat-sheet ER% target** satisfied by the sum of:
  1. **Character Self** (`100.0%` base + ascension ER% + permanent self-kit ER%)
  2. **Weapon** (secondary ER% stat + static weapon passive ER%)
  3. **Artifacts** (2pc/4pc set ER% + Sands ER% main stat + ER% substat rolls)
- `0.0` (or `<= 100.0`) means no ER constraint (`r_er = 0`).
- Required substat rolls:
  ```text
  non_substat_er = char_self_er + weapon_er + artifact_set_er + sands_er
  er_deficit     = max(0.0, er_requirement_pct - non_substat_er)
  r_er           = ceil(er_deficit / 5.508)
  total_er       = non_substat_er + r_er * 5.508
  ```
- Keeping `er_requirement_pct` invariant at the profile level ensures that swapping weapons automatically credits each weapon's ER% toward reducing required artifact ER% (Sands/substats).

### 4.2 Artifact Feasibility & Main Stat Optimization
- **Baseline Roll Budget:** `N_BASE = 27` total substat rolls across all 5 artifacts.
- **Physical Artifact Feasibility Rules:**
  - A substat CANNOT appear on an artifact piece whose main stat is the identical stat (`enforce_main_stat_exclusion: true`).
  - Maximum rolls of any single substat `s` across 5 artifacts: `max_rolls(s) = max_rolls_per_piece * eligible_pieces(s)` (default `max_rolls_per_piece = 6`, so 5 eligible pieces -> cap 30; 4 eligible pieces -> cap 24; 2 eligible pieces -> cap 12).
  - For `CRIT_LOW`, the ER% substat cap is strictly **9 rolls**.
- **Main Stat Search:**
  - For each character, generate the Cartesian product of relevant `(Sands, Goblet, Circlet)` main stats (defaulting to each character's declared `relevant_main_stats` to prune dead stats like DEF% on an ATK-scaler, with an option to run exhaustive search).
  - Evaluate each valid main stat combination using the character's assigned substat mode and select the combination yielding the highest **Team DPS**.
  - If a main stat combination violates ER feasibility (e.g., `r_er > 9` in `CRIT_LOW`), mark that candidate infeasible. If **zero** main stat candidates are feasible for a character, raise `InsufficientERRollBudgetError` with diagnostic details (required ER%, deficit, and best achieved ER%).

### 4.3 Substat Allocation Modes (27-Roll Baseline + 28th-Roll Weights)

Let `r_er` be the minimum integer ER% rolls satisfying `total_er >= er_requirement_pct`.

#### Mode A: `CRIT_HIG`
1. **ER Allocation:** Assign `r_er` rolls to `ER_PCT`. Fail if `r_er > min(27, max_rolls(ER_PCT))`.
2. **Baseline Allocation (`27` rolls):** Let `r_crit = 27 - r_er`. Iterate over all feasible integer pairs `(r_cr, r_cd)` such that `r_cr + r_cd = r_crit` (subject to `max_rolls(CRIT_RATE)` and `max_rolls(CRIT_DMG)`) to find `(r_cr*, r_cd*)` maximizing **Team DPS**. Record `DPS_base`.
3. **Substat Weight Simulation (28th Roll):** For each candidate stat `s` in `candidate_weight_stats` (`CRIT_RATE`, `CRIT_DMG`, `ATK_PCT`, `HP_PCT`, `DEF_PCT`, `EM`, `FLAT_ATK`, `FLAT_HP`, `FLAT_DEF`, plus `ER_PCT` if the character has ER-to-damage conversion):
   - Add `+1` roll of `s` onto the 27-roll baseline `(r_er, r_cr*, r_cd*)` -> total 28 rolls.
   - Compute `DPS_plus1(s)` and weight:
     ```text
     weight_pct(s) = ((DPS_plus1(s) - DPS_base) / DPS_base) * 100.0
     ```

#### Mode B: `CRIT_LOW`
1. **ER Allocation & Hard Cap:** Compute `r_er`. **If `r_er > 9`, raise `InsufficientERRollBudgetError`.**
2. **Free Roll Budget:** `r_crit = 18` (2/3 of 27), and `r_free = 9 - r_er`.
3. **Canonical Baseline (for Main Stat Selection & Weapon Comparison):**
   - Iterate over non-CRIT candidate scaling stats `s_fill` (assigning all `r_free` rolls to `s_fill`) and all feasible `(r_cr, r_cd)` summing to `18`, picking `(s_fill*, r_cr*, r_cd*)` that maximizes **Team DPS**.
4. **Substat Weight Simulation (28th Roll):**
   - For each **non-CRIT** candidate stat `s`:
     1. Assign all `r_free = 9 - r_er` rolls to `s`.
     2. Iterate over feasible `(r_cr, r_cd)` with `r_cr + r_cd = 18` to maximize **Team DPS** -> record `DPS_base(s)`.
     3. Add `+1` roll of `s` (total `r_free + 1` rolls of `s`, 28 rolls total) -> compute `DPS_plus1(s)`.
     4. Report `weight_pct(s) = ((DPS_plus1(s) - DPS_base(s)) / DPS_base(s)) * 100.0`.
   - For **`CRIT_RATE` and `CRIT_DMG`**:
     - Anchor the 27-roll baseline at the canonical 18-CRIT build (`r_free` rolls on `s_fill*`, optimal 18-roll `(r_cr*, r_cd*)`), then add `+1` roll of `CRIT_RATE` or `CRIT_DMG` (28th roll) to compute `weight_pct`.

#### Mode C: `SUPRE`
1. **ER Allocation:** Assign `r_er` rolls to `ER_PCT`. Fail if `r_er > min(27, max_rolls(ER_PCT))`.
2. **Optimal Substat Search (`27` rolls):** Let `r_rem = 27 - r_er`. Search over feasible integer allocations across the character's active Team-DPS-impacting stats (including `CRIT_RATE`, `CRIT_DMG`, `ATK_PCT`, `HP_PCT`, `DEF_PCT`, `EM`, `FLAT_ATK`, `FLAT_HP`, `FLAT_DEF`, and extra `ER_PCT` if ER-scaling exists) to maximize **Team DPS**:
   - Use **exact integer enumeration** whenever active stat dimensions `<= 4`.
   - Use **exact branch-and-bound / multi-start discrete coordinate ascent** when active stat dimensions `>= 5`.
   - Note: For weapons like **Favonius Lance**, CRIT Rate impacts team energy / rotation validity or buff reliability; either enforce a configurable minimum `min_crit_rate_pct` constraint (e.g., for Favonius procs) or model expected proc uptime inside the rotation.
3. **Substat Weights:** **Not computed** (`weights = None`).

### 4.4 Multi-Character Team Optimization
Because `SUPRE` supports (e.g., ATK-scaling or EM-scaling buffers) directly affect carries' damage, team optimization runs in **coordinated passes**:
1. Initialize all characters with valid baseline builds.
2. Optimize `SUPRE` buffers first (maximizing Team DPS), then optimize `CRIT_LOW` / `CRIT_HIG` carries.
3. Repeat coordinate passes across all 4 characters until Team DPS converges (`delta_rel < 1e-6`, typically 1–2 passes, max 5 passes).

---

## 5. Expected Weapon Improvement Workflow

Given a team profile, a `target_character`, and a list of candidate `(weapon_id, refinement)` pairs:
1. Run full team optimization using the profile's **baseline weapon** -> record `Team_DPS_baseline`.
2. For each candidate weapon:
   - Replace `target_character`'s weapon (keeping `er_requirement_pct` fixed).
   - Re-optimize `target_character`'s main stats and substat allocation under their assigned mode (`CRIT_HIG` / `CRIT_LOW` / `SUPRE`).
   - Optionally re-optimize teammates (`reoptimize_teammates: false` by default; `true` if weapon affects teamwide stats/buffs).
   - Compute:
     ```text
     Delta_Team_DPS  = Team_DPS_candidate - Team_DPS_baseline
     Improvement_Pct = (Delta_Team_DPS / Team_DPS_baseline) * 100.0
     ```
3. Output a ranked table showing Weapon, Refinement, Optimal Main Stats (Sands/Goblet/Circlet), ER Rolls Used, Optimal Substat Allocation, Team DPS, Personal DPS Share, and `% Improvement vs. Baseline`.

---

## 6. Outputs & Verification Standards

### 6.1 Required Report Views
1. **Team Summary:** Total Team DPS, rotation duration, per-character damage share (%), optimal main stats, ER rolls used, and final stat sheet.
2. **Substat Weight Table (per `CRIT_HIG` / `CRIT_LOW` character):** `% Team DPS` gain per +1 roll (28th roll) for every candidate stat, plus optional normalized index (`CRIT_RATE = 1.00`).
3. **Weapon Benchmark Table:** Ranked weapon upgrades by `% Team DPS` improvement.

### 6.2 Testing Requirements
- **Unit Tests:** Exact DEF multiplier at Lv.90 vs. Lv.110 (`0.475`), piecewise RES curve, roll budget invariant (`sum(rolls) == 27` for baseline and `28` for weight probes), `InsufficientERRollBudgetError` when `r_er > 9` in `CRIT_LOW`, and main-stat exclusion enforcement.
- **Golden Tests:** At least 2 hand-calculated / Genshin-Optimizer-verified reference cases (single hit + full team rotation) passing within relative error `1e-4`.
