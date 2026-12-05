# `LSO_CustomSkillsPatch` — Console Commands Reference

Open the Daggerfall Unity console (`~` / backtick key by default) to run any of the commands below.

---

## 1. `LSO_CustomSkillsPatch` Commands

### `lso_patch_debug [optional on|off]`
Toggles verbose `[LSO_CustomSkillsPatch][TRACE]` diagnostic logging (defaults to `OFF` on startup). Output is written directly to the in-game Wenzil console (`Wenzil.Console.Console.Log`), falling back to Unity's `Debug.Log` (`Player.log`) if the console is unavailable.

When enabled, it logs:
* Active creature interaction domain changes (`Necromancy`, `AnimalTaming`, `VanillaNymph`, `VanillaSpriggan`, `None`)
* Intercepted `SkillUses` deltas routed from `Nymph` / `Spriggan` / `Centaurian` to `LSO.Necromancy`, `LSO.AnimalTaming`, `Nymph`, or `Spriggan`
* Passive auto-pacify checks (`Unified Auto-Pacify` and `CSF Auto-Pacify`), `"Befriend"` roll math, and `"Follow Me"` roll breakdowns (including Archaeologists Guild `ArchMath` vs. `LSOMath` parity and temporary `targetSkill` / `targetLivePER` overrides)
* Attitude promotions (`Neutral` vs. `PlayerAlly`), mutual target-lock clearing, `VillagerReactions` `HasEncounteredPlayer` clearing, and betrayal lockouts (`PacifyAttempts = 999`)
* HUD inspect popup filtering and conversation menu `"Befriend"` injections

* **Arguments:**
  * `on` / `1` / `true` — Enables trace logging.
  * `off` / `0` / `false` — Disables trace logging.
  * *(Omitted)* — Toggles the current trace logging state.
* **Examples:**
  ```text
  lso_patch_debug
  lso_patch_debug on
  lso_patch_debug off
  ```

---

## 2. Companion `CustomSkillFramework` Commands for Testing `LSO.Necromancy` & `LSO.AnimalTaming`

Because `LSO_CustomSkillsPatch` registers **Necromancy** (`LSO.Necromancy`) and **Animal Taming** (`LSO.AnimalTaming`) with `CustomSkillFramework`, you can use CSF's built-in console commands to test thresholds (`MinAutoPacifySkill = 50`, `MinFriendlyPacifySkill = 75`), buffs, XP forwarding, and Archaeologists Guild training:

### Check Skill Levels, Tiers & Uses
```text
csf_status
csf_debug_ui
```

### Set Skill Levels to Test Auto-Pacify & Friendly Thresholds
```text
csf_set_skill Necromancy 40
csf_set_skill Necromancy 55
csf_set_skill Necromancy 80

csf_set_skill "Animal Taming" 40
csf_set_skill "Animal Taming" 55
csf_set_skill "Animal Taming" 80
```

### Apply Temporary or Permanent Skill Buffs/Drains
```text
csf_buff Necromancy 20
csf_buff "Animal Taming" 15 3600
csf_buff Necromancy 0
```

### Add Uses or Force an Immediate Skill Level-Up
```text
csf_tally LSO.Necromancy 10
csf_tally "Animal Taming" 10
csf_raise_skills Necromancy
csf_raise_skills "Animal Taming"
```

### Test Archaeologists Guild Promotion (When Archaeologists Guild Is Installed)
```text
csf_test_guild_promo 60 Archaeologists
```
