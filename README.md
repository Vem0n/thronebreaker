# Thronebreaker

**A difficulty and immersion overhaul for Crusader Kings III: A Game of Thrones**

> *"Every system should create meaningful risk-reward decisions. The game should put you in holes and give you the possibility - but never the guarantee - of climbing out."*

---

## Status: Work in Progress

Thronebreaker is under active development. The core systems listed below are functional and have been playtested through a 450-year AGOT campaign (Century of Blood bookmark through full Valyrian restoration). Several systems are planned but not yet implemented - see the [Roadmap](#roadmap) section.

**Important:** This mod has been developed and balanced exclusively against **CK3: A Game of Thrones (AGOT)** with a heavy mod stack (~100 mods). It has **not been optimized for vanilla CK3**. The opinion penalties, faction thresholds, and inheritance nerfs are tuned to counteract AGOT's and its submods' positive opinion stacking, dragon mechanics, and Valyrian breeding programs. Running Thronebreaker on vanilla CK3 without AGOT may result in penalties that feel excessively harsh. Balancing for vanilla will be performed once the mod is feature complete and feels satisfying to me.

---

## Mod Structure

| Mod | Purpose |
|-----|---------|
| **thronebreaker** | Core mod - opinion system, factions, scheming, trait fluidity, battle events, pruning, congenital inheritance |
| **thronebreaker_agot** | AGOT compatibility patch - dragon pruning, AGOT death reasons, inheritance defines override, scorpion rebalance |
| **thronebreaker_hf** | House Founders bugfix - fixes infinite event firing, adds AI culture conversion weights |
| **thronebreaker_ab** | Ancient Birthright patch - exotic Valyrian beauty trait tier degradation, blood mage rebalance |

All moddable files are prefixed `zzzzTB_` for load order priority and easy identification.

---

## Implemented Systems

### Vassal Opinion Overhaul

Vassals form opinions based on their **vassal division** (Glory Hound, Courtly, Parochial, Zealot, Belligerent, Minority) - visible in the vanilla UI. Each division evaluates different aspects of your rule:

- **Glory Hounds** judge your martial education, marshal competence, prestige, and battlefield reputation
- **Courtly** vassals care about diplomacy, alliances, succession stability, and whether you host feasts and tournaments
- **Parochial** vassals want economic stability, low taxes, no plagues, and no reckless wars
- **Zealots** demand piety, virtuous traits, and a competent court chaplain
- **Belligerents** respect raw power, prowess, crown authority, and military success
- **Minorities** (different faith/culture) care about tolerance, cultural acceptance, and whether you speak their language

**Councillor competence** is judged on a tier-scaled threshold - an emperor's marshal needs 22+ skill to be considered competent, while a count's only needs 12+. Incompetent councillors generate opinion penalties.

**Powerful vassal resentment** replaces vanilla's flat -40 with a stacking -5 per quarter, capping at -80. Granting a council seat wipes all stacks immediately.

**Tax burden** scales with crown authority as the primary driver. Personality traits (greedy, ambitious, generous, humble) modify the penalty.

### Familiarity Breeds Contempt - Dynamic Opinion Scaling

The single biggest balance problem in CK3 (especially with AGOT and submods) is passive positive opinion stacking. Trait opinions, cultural bonuses, religious modifiers, dragon rider bonuses, fashion, beauty - they add up to +200 or more, drowning out any meaningful dissent.

Thronebreaker adds a **dynamic dampener** that scales with how bloated positive opinion gets:
- Below +60: no effect (early game untouched)
- Above +60: 80% of the excess becomes a penalty ("Familiarity Breeds Contempt")
- A vassal at +200 underlying opinion gets a -112 dampener, landing them at +88

This means your negative modifiers (council resentment, tax burden, stance penalties) actually matter instead of being swallowed by a wall of passive +5s and +10s. Active rulership is rewarded. Coasting is punished.

### Distant Ruler Dampener

Rulers outside your diplomatic range who have never interacted with you no longer inexplicably love you. On title gain, independent rulers outside diplomatic range have their positive opinion zeroed out with a "Distant and Unknown" modifier. When borders shift and they enter your range, the dampener clears automatically.

### Faction Overhaul

- Independence faction: base reluctance -50 (vanilla -150), opinion multiplier -1.0 (vanilla -0.4), power threshold 60% (vanilla 80%)
- Crushed rebellion deterrent: -200 faction join score for 10 years
- De jure loyalty: -50 for vassals inside de jure territory
- Trait-driven joining: ambitious and deceitful vassals join factions even when militarily outmatched
- Rival/nemesis bonuses, post-war opportunism
- Liberty faction modifiers halved vs independence
- Claimant factions: dynasty loyalty blocks, marriage tie considerations

### Dynasty Scheming

Three archetypes of succession murder: **siblings**, **stepmothers**, and **uncles/aunts**. Each has a hidden preflight event that evaluates candidates, followed by a visible event with three choices: scheme, bide time, or accept your place.

- Trait-weighted candidate selection (ambitious, deceitful, sadistic, lunatic weight higher, but anyone not honest/content can scheme)
- AI option weights favor scheming over vanilla's passive defaults
- 5-year cooldown between attempts
- Full murder scheme mechanics - the AI follows through once it starts
- Permanent opt-out option for characters who accept their place

### Trait Fluidity

34 events covering battle, death, betrayal, rulership, imprisonment, religion, social situations, and aging. Characters change based on their experiences - surviving a near-death experience can make you craven, crushing a rebellion can make you cruel, losing a child can break even the strongest will.

- 3-year global cooldown + 10-year pair-specific flags prevent trait spam
- All trait changes trigger vassal list reclassification to keep stance opinions current
- Covers most personality trait transitions in both directions

### Narrative Pruning

Population control through narrative events rather than silent deletion. Characters in large dynasties face dangers appropriate to their station:

- **14 human events**: 8 instant death (bandits, falls, tavern brawls, hunting accidents, disease) and 6 slow death (wasting sickness, festering wounds, the shivers)
- **6 AGOT dragon events**: vanished into the Smoking Sea, flew east past Asshai, lost in Sothoryos, etc.
- **Tier system**: Immune (dynasty under 10 fertile members), Protected (3% - rulers, knights, heirs, dragonriders), Extended (10% - court positions, distant relatives), Distant (50% or 10% with mercy toggle)
- **5-year cooldown on miss** for protected and extended tiers
- **Mercy toggle** decision available to the player

### Congenital Trait Inheritance Nerf

CK2-inspired inheritance probabilities that make breeding programs meaningful instead of trivial:

| Parents | Active Chance | Carrier Chance | Nothing |
|---------|:---:|:---:|:---:|
| Both Active | 40% | 24% | 36% |
| Active + Carrier | 20% | 21% | 59% |
| Active + None | 8% | 8% | 84% |
| Both Carriers | 3% | 8% | 89% |
| Carrier + None | 1% | 5% | 94% |

**Tier reinforcement** (upgrade to higher tier when both parents contribute) reduced to 20% (vanilla 50%).

### Congenital Tier Degradation

The engine doesn't model regression to the mean - two Genius parents either stamp out another Genius or the child gets nothing. Thronebreaker adds post-birth tier correction:

- **Tier 3** (Genius, Beautiful, Herculean): 60% degrade to tier 2, 15% to tier 1, 25% keep
- **Tier 2** (Intelligent, Pretty/Handsome, Robust): 40% degrade to tier 1, 60% keep

Two Genius parents now typically produce Intelligent children, with Genius being the rare jackpot - not the default outcome.

Ancient Birthright's 4-tier exotic Valyrian beauty system gets the same treatment in the thronebreaker_ab patch.

### Battle Events (Phase 1)

Multi-stage battle events for commanders leading armies, with trait-gated triggers, skill checks, and meaningful consequences. Phase 2 (deeper event chains with duel integration) is planned.

### Dragon Combat Rebalance (AGOT)

- **Scorpion effectiveness**: Dragon kill chance per battle tick raised from ~1% to ~6% when enemy has scorpions. Over a full battle (2-3 ticks), that's roughly 12-17% - making scorpions a genuine strategic consideration
### Miscellaneous Defines Tweaks

- Long reign bonus: slower scaling, later start, lower caps
- Prestige/piety opinion: reduced top-end values
- Same dynasty opinion: reduced from 5 to 3
- Powerful vassal flat penalty: zeroed out (replaced by stacking system)

---

## Roadmap

### Planned (High Priority)
- **Neighbor Threat System** - ambitious expanding rulers make bordering rulers nervous, anti-snowball mechanic
- **Coalition/Defensive Alliance System** - building on vanilla's "Threatened by Aggression" modifier
- **Artifact Opinion Nerf** - artifacts providing too much passive opinion

### Planned (Medium Priority)
- **Trait Fluidity Gap Fill** - 25 additional events drafted (redemption arcs)
- **Battle Events Phase 2** - multi-stage event chains with duel integration, companion/Kingsguard mechanics

### Planned (Low Priority)
- Dread overhaul (scale by victim status)
- Economic pressure (war devastation, famines, rebuilding)

---

## Technical Notes

- All files use UTF-8 BOM encoding (required by CK3)
- Event-driven architecture - no polling/pulse checks except for a quarterly safety net
- Performance tested with 100+ mod AGOT playlist
- Stance system uses per-liege variable lists - only relevant vassals are iterated on hooks
- Dynasty scheming uses hidden preflight events in `random_events` blocks (not pulse iteration)
- Script values in `add_opinion` enable dynamic opinion modifiers without periodic recalculation

---

## Compatibility

- **Required**: CK3 1.18.4+, A Game of Thrones mod
- **Compatible**: Anything that doesn't touch the files listed below, if it does, a compatch is needed
- **File overrides**: `yearly_on_actions.txt`, `00_commander_phase_events.txt`, `00_factions.txt`, `00_vassal_stances.txt` - these will conflict with mods that override the same files

---

## License

This mod is provided as-is for personal and community use. Feel free to learn from, modify, or build upon it. Credit appreciated but not required.
