# THRONEBREAKER — Battle Events Draft
# 20 events + chain stages, fired from on_commander_combat_finished
# All gated by danger tier ratio (enemy_strength / your_strength)

## Global Rules
- 1-year cooldown flag per commander (tb_battle_event_cooldown)
- Fires for AI too
- Root = commander character, scope:combat_side, scope:victory
- Danger tier calculated as script value in immediate block

---

## STANDALONE EVENTS (13)

### 1. Stray Arrow
**Tier:** Matched+ (0.7+) | **Side:** Losing | **Chance:** 1-2%
Commander is struck by a stray arrow during retreat.
- **Option A:** Die instantly (weighted high)
- **Option B:** Survive with severe wound (weighted low, martial > 12 or prowess > 10 improves odds)
- Brave characters get slightly higher death chance (they don't duck)
- Craven characters get lower chance to be hit at all (they're already hiding in the back)

### 2. Reckless Charge
**Tier:** Outnumbered+ (1.0+) | **Side:** Losing | **Trigger:** wrathful OR impatient OR (brave AND NOT cautious)
Commander refuses to retreat and charges into the enemy.
- **Option A (hidden):** Prowess check. >= 15: survive with wounds + prestige. < 15: death.
- **Option B:** Followers drag you back (lose prestige, stress for wrathful/brave)
- AI always picks Option A if wrathful

### 3. Heir Falls in Battle
**Tier:** Contested+ (0.4+) | **Side:** Either | **Trigger:** primary_heir is in knights list
Heir is wounded or killed depending on tier.
- Contested: wound + trait shift (brave→cautious possible)
- Matched+: 30% death, 70% severe wound
- Outnumbered+: 60% death, 40% wound
- Player gets stress, opinion shifts from dynasty

### 4. Sworn Shield's Sacrifice (non-chain)
**Tier:** Outnumbered+ (1.0+) | **Side:** Losing | **Trigger:** any knight with is_knight_of = root AND prowess >= 12
Your sworn shield throws themselves between you and an enemy attack.
- Sworn shield enters duel (offscreen, fire-and-forget) with random enemy knight
- You survive regardless — this is the shield doing their job
- If shield dies: memory event later, grief trait shift possible
- If shield survives: prestige for both, opinion boost

### 5. Captured Enemy Commander
**Tier:** Matched+ (0.7+) | **Side:** Winning | **Trigger:** enemy_side.side_commander is alive
You personally capture the enemy commander during the rout.
- **Option A:** Imprison (standard)
- **Option B:** Execute on the field (dread + callous trait shift, stress for just/compassionate)
- **Option C:** Release with honor (prestige + opinion with chivalrous vassals, enemy gets +opinion of you)

### 6. Battlefield Epiphany (Faith)
**Tier:** Desperate (1.5+) | **Side:** Winning | **Trigger:** NOT cynical
Winning against impossible odds shakes your worldview.
- **Option A:** Attribute victory to the gods (zealous trait shift, piety)
- **Option B:** Attribute to your own skill (ambitious/arrogant trait shift, prestige)
- **Option C:** Feel nothing but horror at the carnage (compassionate trait shift, stress)

### 7. Blood Rage
**Tier:** Matched+ (0.7+) | **Side:** Winning | **Trigger:** wrathful OR sadistic OR berserker
Commander loses control during the battle's climax.
- **Option A:** Embrace the fury (prestige, dread, callous/sadistic trait shift, stress for calm/compassionate)
- **Option B:** Regain control (stress for wrathful, but maintain honor)
- Craven characters never get this event

### 8. Comrade Falls Beside You
**Tier:** Matched+ (0.7+) | **Side:** Either | **Trigger:** any_side_knight exists AND count >= 3
A knight fighting beside you is struck down.
- **Option A:** Avenge them (prowess check — success: prestige + brave shift, failure: wound)
- **Option B:** Press on (stress for compassionate, but safe)
- **Option C:** Carry them to safety (lose tactical advantage, martial check, compassionate shift)
- If the knight was a friend: much higher stress, stronger trait shifts

### 9. Enemy Recognizes You
**Tier:** Outnumbered+ (1.0+) | **Side:** Losing | **Trigger:** prestige_level >= 3 OR has_nickname
Enemy soldiers spot you and shout your name. You're being hunted.
- **Option A:** Rally your guard and fight through (martial check)
- **Option B:** Disguise yourself (intrigue check — strip insignia, smear mud on face)
- **Option C:** Surrender with dignity (imprisonment but no wound)
- Failure on A or B: capture or death

### 10. Mercy on the Field
**Tier:** Contested+ (0.4+) | **Side:** Winning | **Trigger:** any enemy wounded/captured knight
You find a wounded enemy knight at your mercy after the battle.
- **Option A:** Spare and ransom (gold + compassionate shift)
- **Option B:** Execute (dread + callous shift, stress for just)
- **Option C:** Heal their wounds and release (major prestige, big opinion boost from enemy, compassionate/forgiving shift)
- If enemy is a rival: executing gives no stress, sparing costs stress for vengeful

### 11. The Standard Falls
**Tier:** Matched+ (0.7+) | **Side:** Losing | **Trigger:** NOT craven
Your battle standard goes down during the fight. Troops waver.
- **Option A:** Charge to recover it (prowess check — success: rally troops, prestige, brave shift. Failure: wound)
- **Option B:** Sound the retreat (lose prestige, troops survive)
- **Option C:** Raise your personal weapon as the new standard (diplomacy check — success: troops rally, big prestige)

### 12. Old Wound Reopens
**Tier:** Contested+ (0.4+) | **Side:** Either | **Trigger:** has_trait = wounded OR has_trait = severely_wounded OR has_trait = maimed
Your old wound betrays you in battle.
- **Option A:** Push through the pain (prowess check, harder than normal. Success: prestige + brave shift. Failure: wound worsens)
- **Option B:** Fall back to the command tent (safe but lose martial opinion from glory hound/belligerent vassals)
- Maimed characters have much worse odds

### 13. Fog of War
**Tier:** Contested+ (0.4+) | **Side:** Either | **Trigger:** random, lower weight
Confusion on the field — you briefly attack your own allies before realizing.
- **Option A:** Blame the fog (small prestige loss)
- **Option B:** Own the mistake publicly (stress but honest/humble trait shift possible)
- **Option C:** Blame a subordinate commander (intrigue check — success: no consequences, failure: big opinion loss + deceitful shift)
- Friendly fire wounds a random knight on your side (minor wound)

---

## CHAIN EVENTS (7 chains)

### Chain 14. Lost on the Battlefield (5-6 stages)
**Tier:** Matched+ (0.7+) | **Side:** Losing | **Trigger:** NOT wipe

**Stage 1 — Separated**
You're cut off from your main force during the retreat. Dust, blood, chaos.
- **Option A:** Try to find your way back (proceed to Stage 2)
- **Option B:** Hide and wait for nightfall (learning/intrigue check — success: escape clean, skip to resolution. Failure: enemy patrol finds you → Stage 3)

**Stage 2 — Encounter**
You stumble into a group of enemy soldiers.
- **Option A:** Fight through them (prowess check — success: Stage 5 resolution, failure: wound + Stage 3)
- **Option B:** Try to talk your way past (diplomacy/intrigue check — success: escape, failure: they see through it → Stage 3)
- **Option C:** Run (martial check for tactical retreat — success: find another path → Stage 4, failure: cornered → Stage 3)

**Stage 3 — Cornered**
Enemy troops close in. You spot a battered weapon/shield on the ground among the fallen.
- **Option A:** Pick up the artifact and fight (create common artifact weapon/shield → prowess+martial check with small bonus from artifact. Success: Stage 5. Failure: wound + Stage 4)
- **Option B:** Fight bare-handed / with current weapon (prowess+martial check, no artifact bonus. Success: Stage 5. Failure: wound + Stage 4)  
- **Option C:** Surrender (70% taken prisoner, 30% killed on the spot because troops don't recognize you)
  - If sworn shield participating in battle: **hidden option appears** — sworn shield rushes in (offscreen duel with nearest enemy, chain continues to Stage 4 instead of ending)
  - Surrender kill chance drops to 15% if sworn shield is present (they buy you time even before the hidden option)

**Stage 4 — Last Stand / Escape Route**
You've broken through or your shield bought you time. One final obstacle.
- **Option A:** Scale a ravine/cross a river (martial check — success: escape. Failure: wound + captured)
- **Option B:** Fight the pursuing riders (prowess check, harder. Success: escape + prestige. Failure: death)
- **Option C:** If brave friend/heir in knights list: they find you and cover your retreat (friend/heir enters offscreen duel, you escape. They may die.)

**Stage 5 — Resolution**
You made it back to friendly lines, battered and changed.
- Trait shifts based on choices made: brave if you fought, paranoid if you hid, humble if you surrendered and survived
- If you have the picked-up artifact: 70% chance it upgrades to Famed rarity (the weapon that saved your life becomes legendary)
- If sworn shield died during chain: grief modifier, strong opinion from martial vassals (respect for the shield's sacrifice)
- If heir died during chain: succession crisis stress, dynasty opinion shifts
- Prestige gain/loss based on how you survived
- Memory created: "Survived the Battle of [location]"

### Chain 15. Duel of Champions (3 stages)
**Tier:** Matched+ (0.7+) | **Side:** Either | **Trigger:** brave OR has_trait = ambitious, prowess >= 10

**Stage 1 — The Challenge**
Before the main battle joins, an enemy champion rides forward and challenges your side.
- **Option A:** Accept personally (→ Stage 2, you duel via configure_start_single_combat_effect with OUTPUT_EVENT)
- **Option B:** Send your best knight (offscreen duel, → Stage 3 immediately)
- **Option C:** Refuse the challenge (lose prestige, coward reputation, stress for brave)

**Stage 2 — Personal Duel Aftermath (OUTPUT_EVENT from your duel)**
- If you won: massive prestige, enemy morale break, brave/arrogant shift, potential nickname
- If you survived but lost: wound, captured by enemy OR escape with shame
- If enemy died: their army may waver (hidden modifier to battle outcome if combat_phase supports it)

**Stage 3 — Champion Result**
Your champion fought.
- Champion won: prestige for you (less than personal), champion gets glory
- Champion lost: morale blow, you regret not going yourself (stress for brave), champion dead/captured

### Chain 16. The Bridge / Chokepoint (3 stages)
**Tier:** Outnumbered+ (1.0+) | **Side:** Losing/Defending | **Trigger:** commander is NOT craven

**Stage 1 — Tactical Decision**
Your retreat is cut off except for a narrow bridge/pass. Someone must hold it.
- **Option A:** Hold it yourself (→ Stage 2)
- **Option B:** Order your sworn shield / best knight to hold it (offscreen duel chain, → Stage 3)
- **Option C:** Collapse the bridge / block the pass (martial check — success: escape but lose baggage train. Failure: enemy crosses anyway, → Stage 2)

**Stage 2 — Holding the Line**
You fight wave after wave at the chokepoint (series of prowess checks, each harder).
- 3 rounds: each success = prestige + one more round. First failure = wound + fall back.
- Survive all 3: legendary prestige, "the Unyielding" nickname potential, brave shift
- Fall at round 1: wound + captured
- Fall at round 2-3: wound but troops escaped, you're dragged to safety

**Stage 3 — The Rearguard's Fate**
Your chosen champion held the line.
- Check if champion is alive after offscreen duel
- Alive: legendary prestige for them, loyalty opinion bonus to you, brave trait shift for champion
- Dead: grief, memory event, your troops escaped thanks to their sacrifice, prestige + piety

### Chain 17. Ambush Turned (2 stages)
**Tier:** Desperate (1.5+) | **Side:** Winning (you turned it around) | **Trigger:** martial >= 14

**Stage 1 — Turning Point**
You spotted the enemy's weakness and exploited it, turning a desperate defense into a rout.
- **Option A:** Press the advantage ruthlessly (dread, gold from looting, callous shift)
- **Option B:** Accept the victory with restraint (prestige, compassionate shift)
- **Option C:** Pursue the fleeing enemy commander personally (→ Stage 2)

**Stage 2 — The Pursuit**
You chase down the enemy commander.
- Prowess/martial check: success = capture/kill them (big prestige, dread). Failure = ambushed by their rearguard (wound, ironic reversal)
- If enemy commander prowess > your prowess: forced duel (configure_start_single_combat_effect with OUTPUT_EVENT)

### Chain 18. Night Battle (3 stages)
**Tier:** Matched+ (0.7+) | **Side:** Either | **Trigger:** random, low weight

**Stage 1 — Darkness Falls**
Battle extends into the night. Chaos multiplies.
- **Option A:** Light torches and press on (gives away position but maintains formation)
- **Option B:** Fight in darkness (intrigue check — high intrigue characters fight better in chaos)
- **Option C:** Use the darkness to withdraw (martial check — success: clean retreat. Failure: scattered → Lost on Battlefield chain Stage 1)

**Stage 2 — Shadows**
Based on Stage 1 choice:
- Torches: enemy archers target the light (wound chance), but you maintain unit cohesion (martial bonus)
- Darkness: confused melee, friendly fire risk (random knight wounded on your side), but chance to strike enemy commander by surprise (intrigue check → capture)
- Withdraw failed: feeds into Lost chain

**Stage 3 — Dawn**
Morning reveals the aftermath.
- Trait shifts based on choices: paranoid from night fighting, brave from pressing on, craven from retreating
- If you captured enemy commander in the dark: big prestige + "the Shadow" or "the Night Wolf" nickname potential
- Stress for calm/patient characters from the chaos

### Chain 19. Siege Sortie (3 stages)
**Tier:** Outnumbered+ (1.0+) | **Side:** Losing (defender) | **Trigger:** battle at a holding (siege context)

**Stage 1 — Desperate Sortie**
You're besieged and sally forth in a desperate attack.
- **Option A:** Lead the charge personally (→ Stage 2)
- **Option B:** Direct from the walls (martial check for tactical coordination — success: sortie damages enemy siege. Failure: sortie fails, morale loss)
- **Option C:** Focus on one objective — burn their siege equipment (intrigue/martial check — success: siege delayed massively. Failure: troops cut off)

**Stage 2 — In the Breach**
You're in the thick of the sortie.
- Prowess check: success = break through enemy camp, reach supply wagons. Failure = pushed back with wound.
- If you reach supplies: **Option A:** Burn everything (enemy starves, siege lifts eventually) **Option B:** Steal supplies back to your walls (extend your siege duration)

**Stage 3 — Return**
Getting back behind the walls.
- Martial check to organize fighting retreat back to the gates.
- Success: safe return + prestige + brave shift + defender morale boost
- Failure: gates close with you still outside → surrender/death/rescue by sworn shield

### Chain 20. The Parley (3 stages)
**Tier:** Outnumbered+ (1.0+) | **Side:** Losing | **Trigger:** diplomacy >= 12 OR has_trait = gregarious

**Stage 1 — Offer to Talk**
You raise the peace banner mid-battle seeking parley with the enemy commander.
- **Option A:** Genuine parley — seek terms (→ Stage 2)
- **Option B:** Feigned parley — buy time for your troops to reposition (intrigue check. Success: tactical advantage, resume battle. Failure: enemy sees through it, honor destroyed, deceitful shift → Stage 3)
- **Option C:** Call it off, resume fighting (no consequences)

**Stage 2 — At the Table**
You meet the enemy commander between the lines.
- **Option A:** Offer tribute/concessions to end the battle (gold cost, but troops survive)
- **Option B:** Challenge them to single combat to decide the battle (→ duel with OUTPUT_EVENT, winner takes all)
- **Option C:** Attempt to intimidate (dread check + martial. Success: enemy retreats. Failure: they laugh and fighting resumes with morale penalty for you)
- **Option D:** If deceitful/schemer: attempt assassination at the parley table (intrigue check. Success: enemy commander dies, massive dread + dishonor. Failure: you're captured + massive opinion penalty realm-wide)

**Stage 3 — Betrayal Revealed**
Your false parley was exposed.
- Enemy refuses further negotiations
- Massive opinion penalty with all characters who have honest/just traits
- Your own vassals lose respect (deceitful opinion modifier)
- Battle resumes with enemy enraged (harder fight)

---

## ARTIFACT NOTES

For Chain 14 (Lost on Battlefield) Stage 3:
- Create common-rarity weapon or shield artifact: `create_artifact` with quality = 15, wealth = 15
- Type: random between sword, axe, mace (or shield as flavor — use armor slot since shields aren't equippable)
- Name: "Battered [Weapon]" / "Scarred Shield"
- At Stage 5 resolution: if artifact exists on character, use `change_artifact_quality_effect = { AMOUNT = 55 }` (15→70 = famed) with 70% chance
- Upgraded name: "[Weapon] of [Battle Location]" or "Salvation of [Character Name]"

---

## WEIGHT DISTRIBUTION NOTES

Not all events should be equally likely. Rough weights per battle:
- 60-70% chance of NO event at all (most battles are uneventful)
- Standalone events: weighted by personality traits + danger tier
- Chain events: rarer (10-15% of events that DO fire), heavier consequences
- Death events: very rare (stray arrow 1-2%, reckless charge 3-5% when eligible)
- Multiple events should never fire from the same battle
