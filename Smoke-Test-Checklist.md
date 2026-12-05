# `LSO_CustomSkillsPatch` — Smoke Test Checklist

Enable verbose trace logging in the Daggerfall Unity console (`~`) before running tests so you can verify exact skill routing, roll math, and state transitions:
```text
lso_patch_debug on
```

---

## 1. Initialization, Settings & Vanilla Skill Restoration

* [ ] **Startup Log Verification**
  * Launch a game with `CustomSkillFramework`, `Language Skills Overhaul`, and `LSO_CustomSkillsPatch` enabled (plus `Archaeologists` and `VillagerReactions` if testing optional compatibility).
  * Confirm `[LSO_CustomSkillsPatch] Ready -> ...` prints in `Player.log` / Unity Console with no errors or warnings.
* [ ] **Language Skills Rebalance Guardrail**
  * Temporarily disable `Language Skills Rebalance` in LSO settings and load in; confirm the HUD warning (`Enable 'Language Skills Rebalance' in LSO settings...`) displays. Re-enable afterward.
* [ ] **Custom Skills Registered in Character Sheet (`F5`)**
  * Open the Character Sheet and verify **Necromancy** (`INT`, `1.5x`) and **Animal Taming** (`PER`, `1.5x`) appear with proper descriptions and VSP progress bars (when VSP is installed).
* [ ] **Vanilla Skills & Text Restored (`Sylvan Tongue` Removed)**
  * Verify **Nymph**, **Spriggan**, and **Centaurian** display their original vanilla names and `TEXT.RSC` descriptions (not `Sylvan Tongue`).

---

## 2. XP Routing & Log Filtering (Zero Cross-Skill Leakage)

* [ ] **Animal Taming (`LSO.AnimalTaming`)**
  * Interact with / pacify a **Rat** or **Grizzly Bear**.
  * Confirm `[TRACE]` logs `Intercepted +X uses on Skills.Spriggan (Animal) -> refunded and forwarded to 'LSO.AnimalTaming'`, **Spriggan** uses do not increase, and console logs read `using Animal Taming skill`.
* [ ] **Necromancy (`LSO.Necromancy`)**
  * Interact with / pacify a **Skeleton** or **Zombie**.
  * Confirm `[TRACE]` logs `Intercepted +X uses on Skills.Nymph (Undead) -> refunded and forwarded to 'LSO.Necromancy'`, **Nymph** uses do not increase, and console logs read `using Necromancy skill`.
* [ ] **Vanilla Nymph & Spriggan Isolation**
  * Interact with a **Nymph** (`CareerIndex 10`) and a **Spriggan** (`CareerIndex 2`).
  * Confirm XP goes strictly to vanilla **Nymph** and **Spriggan** (not **Centaurian**, **Necromancy**, or **Animal Taming**), and console logs show `using Nymph skill` / `using Spriggan skill`.

---

## 3. Passive (Auto) Pacification & `MinAutoPacifySkill`

* [ ] **Below `MinAutoPacifySkill` (Default `50`)**
  * Set **Animal Taming** to `40` and approach a hostile **Rat** with LSO auto-pacify enabled.
  * Confirm `[TRACE]` logs `CSF Auto-Pacify ('Animal Taming'): skipped (liveSkill=40 < MinAutoPacifySkill=50)`.
* [ ] **At or Above `MinAutoPacifySkill` (`50+`)**
  * Set **Animal Taming** to `80` (`>= MinFriendlyPacifySkill`) and let auto-pacify succeed on a **Rat**.
  * **Expected:** The Rat becomes **Neutral** (`IsHostile = false`, keeps its original faction team) — it does **not** promote to `PlayerAlly` automatically on sight.
* [ ] **Optional `HumanoidAutoPacify` Toggle**
  * With `HumanoidAutoPacify = false`, verify **Streetwise** / **Etiquette** do not auto-pacify bandits/knights on sight.
  * Enable `HumanoidAutoPacify = true` and verify thieves/rogues roll against **Streetwise** while knights/mages roll against **Etiquette** (and guards are skipped unless `CanPacifyGuards = true`).

---

## 4. Active Click-Pacification & `MinFriendlyPacifySkill` (`75`)

* [ ] **Active Pacify Below `MinFriendlyPacifySkill` (`< 75`)**
  * Set **Animal Taming** to `60` and actively click-pacify a **Bear** or **Rat**.
  * **Expected:** The creature becomes **Neutral** (`IsHostile = false` on its original faction team), does not fight nearby allies of its own species, and does not attack enemies on your behalf.
* [ ] **Active Pacify At or Above `MinFriendlyPacifySkill` (`75+`)**
  * Set **Animal Taming** to `80` and actively click-pacify a **Rat**.
  * **Expected:** The creature becomes **Friendly** (`MobileTeams.PlayerAlly`) and will defend you against hostile enemies.
* [ ] **Group Pacification Mutual Infighting Prevention**
  * Encounter a group of 2–3 hostile **Rats** with **Animal Taming** at `80+` and actively pacify them one by one while they are fighting each other.
  * **Expected:** As each Rat becomes `PlayerAlly`, mutual `Target` / `SecondaryTarget` locks clear immediately and the friendly Rats stop attacking each other.

---

## 5. Conversation Menu `"Befriend"` & `"Follow Me"` Rolls

* [ ] **`"Befriend"` Visibility Gate**
  * Talk to a **Neutral** creature with skill `< 75` -> confirm `"Befriend"` does **not** appear.
  * Raise skill to `75+` and talk to a **Neutral** creature -> confirm **`"Befriend"`** appears directly above **`"Goodbye"`** across multiple consecutive conversations.
  * Talk to a creature that is already **Friendly (`PlayerAlly`)** -> confirm `"Befriend"` is hidden.
* [ ] **`"Befriend"` Roll Execution (Success & Failure)**
  * Select **`"Befriend"`** on a Neutral creature and check `[TRACE]` for `Befriend [ArchMath/LSOMath] ... penalty=-X`.
  * **On Success:** HUD shows `<Enemy> now considers you a friend (<Skill>).`, creature becomes `PlayerAlly`, mutual friendly targets clear, and `+3` skill uses are awarded.
  * **On Failure:** HUD shows `<Enemy> remains wary (<Skill>).`, creature stays **Neutral**, `+1` skill use is awarded, and `"Befriend"` is no longer offered on that creature.
* [ ] **`"Follow Me"` Friendly Bonus (`+20`), Luck & Toughness Scaling**
  * With `ConversationDiceRolls = true`, click **`"Follow Me"`** on a Neutral vs. Friendly (`PlayerAlly`) creature and inspect `[TRACE]` (`Follow Me ... LUC=+X, friendly=+20/+0, party=-Y, tough=-Z -> chance=.../180`).
  * **On Success:** Picker closes cleanly, party fanfare plays, and creature joins `enemyFollowers`.
  * **On Failure:** Picker closes immediately, multi-line failure popup displays (`<Enemy> doesn't understand you.` / `(<Skill> skill check failed)`), creature does **not** join your party, and `"Follow Me"` is hidden on subsequent talks with that creature.

---

## 6. Betrayal Lockout & UI / Character Sheet Polish

* [ ] **Betrayal & Anti-Re-Pacification Lock**
  * Attack a pacified (Neutral or Friendly) creature until it turns hostile (`IsHostile = true`).
  * Click the betrayed creature again -> confirm it cannot be re-pacified (`"<Enemy> is no longer interested."`).
* [ ] **Character Sheet (`F5`) Stat Integrity**
  * Look directly at a creature while Archaeologists Guild (`OverridePacification = true`) is active, then immediately press **`F5`**.
  * **Expected:** **Personality** displays your true base value (plus any real spell/enchantment buffs), never jumping to `100` from temporary pacification math.
* [ ] **HUD Inspect Popup Filtering (Normal vs. `Info` Mode)**
  * **Normal / Grab / Talk Mode:** Click a creature to pacify or talk -> confirm redundant `"You see a <Enemy>."` HUD text is suppressed.
  * **`Info` (Inspect) Mode:** Switch to `Info` mode and click a creature -> confirm `"You see a <Enemy>."` **does** display, while LSO's `"<Enemy> is no longer interested."` text is stripped.

---

## 7. Optional Archaeologists Guild Compatibility

* [ ] **Unified Math Parity (`OverridePacification = true`)**
  * With Archaeologists Guild loaded and `OverridePacification = true`, confirm `[TRACE]` logs `ArchMath` (`.../130`) for passive auto-pacify and `"Befriend"`, and active click-pacify odds reflect weapon sheathing (`+10` sheathed / `-25` drawn), `PER`, `LUC`, and `Comprehend Languages`.
* [ ] **Guild Training & Advancement**
  * Visit an Archaeologists Guild trainer -> confirm **Necromancy** and **Animal Taming** appear in the training list, respect the guild's `PermanentIntelligence` skill cap, and count toward Archaeologists Guild rank progression.

---

## 8. Optional `VillagerReactions` & `CityWatch` Guard Compatibility

* [ ] **Town Walkthrough With Recruited Followers & Pacified Creatures (`CrimeCommitted == None`)**
  * With `VillagerReactions` enabled, bring a recruited creature follower (`"Follow Me"`) or pacified creature into an exterior town and walk past villagers and guards.
  * **Expected:** Villagers do **not** panic (`"A nearby villager has ran away."` does not trigger), and `CityWatch` / allied guards do **not** attack your follower or pacified creature.
* [ ] **Hostile Enemy & Active Crime Guardrails**
  * Spawn a genuinely hostile enemy in town with your follower nearby -> confirm `VillagerReactions` panics at the hostile enemy and spawned guards engage **only** the hostile enemy (leaving your follower alone).
  * Commit a crime in town or transform into Beast Form -> confirm normal `VillagerReactions` panic and hostile `CityWatch` guard spawns resume immediately.
