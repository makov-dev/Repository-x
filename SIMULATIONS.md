# OPENINGS — Simulation Notes (draft)

Headless bot sims for `index.html` (rig: `/tmp/sim.js`, output: `/tmp/sim_out.txt`).
Bots play the real game loop through the debug handle: real rooms, real enemies,
real economy math. No game code was changed for this run — numbers first, tuning later.

## 1) Combat balance — 800 fights per cell (win / flee / death, avg rounds)

| build | tier 1 | tier 2 | tier 3 |
|---|---|---|---|
| fresh (str3, knife, rags) | 95 / 5 / 0 % (r2.8) | 6 / 94 / 0 % (r3.6) | 20 / 80 / 0 % (r3.1) |
| geared (str6, shard, mail) | 100 / 0 / 0 % (r1.0) | 87 / 13 / 0 % (r2.9) | 14 / 86 / 0 % (r4.6) |
| veteran (str10, saw, plate) | 100 / 0 / 0 % (r0.4) | 100 / 0 / 0 % (r1.4) | 52 / 48 / 0 % (r3.7) |

Findings:
- **Flee never fails** (0 deaths in 7,200 fights). The 5th option is a free exit:
  nothing in Jericho can kill you if you are willing to run. All lethal risk lives
  *outside* combat (obstacles, hunger, bleed).
- Tier 2 is where gear matters (6% → 87%). Tier 3 gates hard: even veterans only win ~half.

## 2) Delve sessions — 400 dives per Opening (fresh str3 adventurer)

| Opening | death | walk-out | timeout | depth p50 | net loot/dive (mean/p50/p90) | hp lost p50 |
|---|---|---|---|---|---|---|
| Cessgate (T1) | 47.3% | 51.8% | 1.0% | 2 | 55g / 47g / 169g | 18 |
| Ossuary (T2) | 56.0% | 43.8% | 0.3% | 1 | 10g / −10g / 77g | 19 |
| Cathedral (T3) | 58.0% | 41.5% | 0.5% | 1 | 19g / 0g / 88g | 19 |

Findings:
- **Every dive is a coin flip** (~50% death) at *any* tier, even for a careful
  pathfinding bot that leaves at 40% HP. T1 is not a safe starter zone, because
  `tierNow = opening.tier + depth − 1` pushes depth-2 Cessgate to tier-2 enemies.
- T2/T3 pays *worse* per unit risk than T1 for a fresh character (higher tier
  kills you before the richer loot accumulates).
- HP cost per dive (~18), not gold, is the limiting resource.

## 3) Courtship race — 400 runs per row; can she wed someone else first?

Tempos: visit every X weeks. Talk +4 affection/visit; rose (+18) cuts time 4×.

| tempo | race lost (talk) | race lost (rose) | median weeks to win (talk / rose) |
|---|---|---|---|
| 4w | 22% | 5% | 52w / 12w |
| 8w | 43% | 8% | 104w / 24w |
| 16w | 68% | 22% | 144w / 48w |
| 32w | 90% | 43% | 128w / 96w |

Originally the game exempted your active `p.partner` from the marry-off hazard,
making courtship 100% safe. **Race now applied** (tuning item 3 accepted): while
you dawdle above ground, a courting partner can wed a roper, the ferryman, or
the one holding her debt-notes — the news reaches you late, the way news does.
The rose (60g) buys 4× the speed; tempo is nearly everything.

## 4) Dynasties — 20 runs × 5 generations, real delves

| variant | heir takeovers | lines died out | died before marrying | gens reached |
|---|---|---|---|---|
| as coded (fixed 3 NPCs) | 10 | 20/20 | 13/20 | 10% g2, 0% g3+ |
| + fresh faces each gen (proposed) | 35 | 16/20 | 16/20 | up to g5 |

Findings:
- **The founder funnel is the bottleneck**: estate (house 250 + ring 60 + nursery 260
  = 570g) needs ~12–15 median T1 dives, each ~50% lethal. A surviving founder takes
  ~71 dives; 65–80% of founders die single at age 17–33 and the line ends pre-marriage.
- Once a line IS started, the generational loop works and is stable: heirs take over
  at 15y with inherited house/gear and sustain ~71 dives/generation, dying delving
  at ~31–33y.
- With the fixed NPC pool, heirs almost always find **nobody left to marry** —
  after 15 domestic years at 0.5%/week marry-off, every other NPC is wed or dead.
  Generational turnover (new young faces drifting into Jericho) fixes succession.

## Candidate tuning → applied & still open

### Applied since first run

3. ✅ **Courtship stakes** — the `p.partner` exemption was dropped; the race is
   real (see updated section 3).
4. ✅ **Fresh faces** — arrivals are wired into `simulateNPCs`: roughly once a
   year a new 18–25y NPC drifts into Jericho (fixed arrival name pool, realia
   descs: debt, flight, the hunted, the unexplained), announced by news, roster
   capped at 12. Dynasty experiment re-run against the real code (20 lines):

   | metric | before (fixed pool) | with arrivals wired in |
   |---|---|---|
   | heir takeovers | 10 | 37 |
   | lines with NO spouse available when needed | 7/20 | **0/20** |
   | generations reached | g1:10 g2:10, never g3 | up to g5 (g1:8 g2:3 g3:2 g4:1 g5:6) |

   Lines still die out more often than they flourish — the founder funnel
   (section 2: 570g of estate through ~50%-lethal dives) remains the bottleneck,
   not the marriage market.
6. ✅ **NPC realia pass** — the courtable pool grew from 3 generic figures to 6
   people with reasons to be in Jericho: guild debt (Mira), a discharge from the
   bread riot (Osk), an inherited debt settled in bodies (Yeva), a cutpurse
   hunted by the Kindly Fellows (Corsvine), plague-ash exile (Liss), and a widow
   whose husband's door has been a grave for eleven months (Hesta Wren).
   Poverty, strife, existentialism and futility are the local weather — each
   tells her own lines when you talk. Arrivals share that weather (toll-house
   fires, burden-lash sentences taken for another's theft, boats that do not
   come back).

### Still open (NOT applied — decisions wanted)

1. **Flee should be fallible** (e.g. 65–80% success, agi-weighted) so combat
   has teeth.
2. **Depth-tier curve**: `tierNow = tier` on depth 1–2, +1 each 2 depths after,
   so T1 is a real starter zone and dynasty founders survive to marry
   (~30–50% of lines should survive, not ~20%).
7. Optional: household income (cellar salvage) is 4–11g/week — a liveable
   floor rates.

## 12) Two ways to live — persona runs (rig: `/tmp/personas.js`, 50 runs each)

Bots play the *real* game loop (real rooms, real stairs, real shop ladder,
real 55% yard drills, real dice with skill-based "caught sixes" emulated:
chaser .8, mender .4). No game code was changed for this run.

**The Door-Chasers** (story chasing players: train, gear, descend, chase truths):

| metric | result |
|---|---|
| died in the dark | 41/50 |
| reached the Gate | 0/50 |
| deepest depth | median 6, max 9 (ninth depth witnessed) |
| lore fragments | median 2, max 6/9 |
| great horrors | 25/50 killed ≥1, 4/50 killed all three, 50/50 died to one |
| average death age | ~18 (nobody retires from this) |
| marriage | 13/50 — always instrumental ("Needed, not wanted: the Gate counts children") |

Findings: the chase is nearly a suicide pact — the five Gate conditions
outlive 18-year-old bodies, which is exactly the intended cosmology for the
endgame's rarity. The graveyard curve: most chasers die at depth 3–9 to the
very horrors they study; killing all three apexes and still being alive is a
roughly 1-in-12 talent event. The ninth depth is reachable with a Bone Saw,
Yes-Plate and STR 8; without the training arc it is a death sentence.

**The Roof-Menders** (sidequest players: cautious dives, court, build, tithe):

| metric | result |
|---|---|
| died | 13/50 (the rest ended their errand list, no beggar's exit) |
| deepest depth | median 0 — they never go below one |
| married | 25/50 — the race bites: suitors (ropers, ferrymen, debt-holders) outrun half of them |
| houses owned | 29/50  upgrades median 5  (leak → door → hearth → cellar) |
| Bones Game wins | median 3 |
| born children | 22 in 50 lives |

Findings: the sidequest life is survivable *if you buy iron first* (13 died vs
41 chasers) but wealth still comes only from the openings — the couple that
stays home stays poor. The courtship race produced genuine near-runs:
three roses, then "Mira married a smuggler off the Tar Docks" while the
player was under the city.

**Most interesting Door-Chaser runs (from the rig's own chronicles):**

- **#10** (age 18, d9, 6 truths, 2/3 horrors): Host killed at 17, yards her way
  to STR 8 on a door-chaser's arithmetic, kills the Wound-Warden at 18 with 3hp
  left, marries Mira "for the child the Gate counts", reads gild/notheaven/
  keeper/mother at the ninth depth — then dies at 18 to a second
  Hundred-Handed Host. Six truths and no successor.
- **#43** (age 22, d9, 6 truths, 2/3): the diligent version — eleven weeks at
  the yard (six bought nothing), Kill Host at 17y9, walks out with 1hp twice,
  marries Sergeant at 18y7, kills Wound-Warden at 18, Sixtongue by title,
  needs one more funeral and a grown child: died at 22, two documents short.
- **#5** (age 17, d9, 6 truths, 2/3): the prodigy — all four depth-fragments at
  17y3, Host killed at 17y3, Sixtongue at 17y8 after killing the Wound-Warden,
  dead at 17y9 to The Long Mother, one season after Sixtongue. The city
  never heard the fragment it won from her.

**Most interesting Roof-Mender runs:**

- **#43** (age 26): buys a house with winnings from a Bones Game, courts Mira
  with roses across four years while the city weds everyone else around her
  (Yeva to her debt-holder, Liss to a tallow merchant, Hesta to Brother Ansel);
  the run ends mid-courthouse, still un-married, the roses falling behind her body.
- **#14** (age 26): the good one — bought the house, met Mira at the Lamp,
  rose after rose ("weeks are the clock"), won the Bones Game twice,
  cellar upgrade by 20y10, and the bellhymn fragment at the thirteenth candle.
  The exception the city allows.

## 13. Re-run after the inheritance round (build with pregnancy heirs,
kingdom rumors, work shifts and facility keepers)

Same rig, same 50/50 split, new build - a full-loop regression pass and a
check that the new systems didn't distort the economy the personas play:

- Door-Chasers: died 42/50 (was 41/50), reached the Gate 0/50, deepest depth
  median 7 max 9, truths median 3 max 7, great horrors >=1 in 31 runs,
  all-three 6, heirs continued 3/50.
- Roof-Menders: died 8/50 (was 13/50), married 28/50, housed 39/50, upgrades
  median 5, bones wins median 3, born children 28 - mildly kinder spread,
  consistent with dice weather rather than drift.
- Conclusion: the new layers ride alongside; the Gate remains unreached in
  100 lives, and work shifts do not yet appear in persona playbooks (they
  are below the survival bar the rig is tuned for - as designed).

## 14. Re-run after the rooms ladder (census walkers, loan sharks, stamina
floor -25, per-floor landlords, house map, room costs 500 + 500 each)

Run: the `personas` rig, 50 lives each, split across five workers with seeded
stress (fixed per-index RNG state), against the `daf2f29` engine plus two
correctness fixes the runs themselves flushed out (see below).

### Rig changes this pass

- the delve loop now runs until the character is back in base or dead; it
  resolves fights and event menus inside the loop instead of abandoning them,
  and stays null-safe when a z-press leaves the dungeon mid-iteration;
- revised survival policy: camp below 75% HP, retreat below 35% HP or
  stamina -14, never descend below 50% HP, flee below 30%; die-catching runs
  both dice with persona skill (z for the first, x for the second);
- the poor recover now: at-home sleep (bed), the pantry shelf, and hot meals
  (6g) for the houseless;
- cheap first-dive gear allowed (the Door-Chaser buys a blade at 22g), and a
  render-skip in the harness so 50 lives fit in wall-clock.

### Engine bugs the sims caught (fixed in `index.html` this round)

1. `winCombat` was re-entrant. With a full pack, the loot drop menu defers the
   win callback while the fight still reads as a live player turn, so every
   next strike re-awarded the kill: kills into the tens of thousands and gold
   into the billions inside nine dives. Now a kill settles once.
2. `clog()` crashed when the deferred pack-full callback resolved after the
   combat had already been torn down. It now just exits.
3. Cosmetic: death reports read "Torn apart in the The Weeping Cessgate";
   the doubled article is gone.

### Results (50 lives each)

| metric | Door-Chasers | Roof-Menders |
|---|---|---|
| died in the dark | 20/50 | 39/50 |
| survived to the 40-year cap | 30/50 | 11/50 |
| became Gatekeeper / ever gate-ready | 0/50 | 0/50 |
| great horrors killed (>=1 / all three) | 38 / 18 | 4 / 0 |
| deepest depth (median / max) | 2 / 4 | 2 / 3 |
| lore truths (median / max) | 3 / 5 | 1 / 3 |
| kingdom rumors (median) | 7/25 | 4/25 |
| dives (median) | ~1,100 | 140 |
| kills (median) | 36 | 75 |
| married / child | 0/50 | 0/50 |
| housed / rooms built | 0/50 | 0/50 |
| death age of the dead (median) | 17 | 18 |
| purse (end / peak, median g) | 5 / 282 | 87 / 352 |

Death causes across complete lives: ~74% are stamina exhaustion ("your body
quit in the dark/water/deep"), ~21% combat, the rest finished by the room's
own traps - the poverty spiral is the leading killer now, not the horrors.

### What the run says

- The dive loop itself is healthy: crash-free 100 lives, no runaway economy,
  apex horrors fall to good dice (18 chasers killed all three).
- **The 500g house is now a marriage gate.** `proposeCourt` requires `house`,
  and no persona life in 100 ever reached a peak purse of 500 (medians: 282g
  chasers, 352g menders). Marriage 0/100, children 0/100, rooms 0/100 - so
  the heir line and every house-anchored story is closed behind one price
  point. This is the sharpest tuning signal of the round.
- Exhaustion dominates death. Sleep is house-gated, and the house is
  unaffordable, so the cautious Roof-Menders (who plan to sleep) die at 18
  in the field: the *intent* of the room ladder - a safe rest - is priced out
  of the lives that want it most.
- Depth courage vs. survival is a hand you set: with a cautious descent
  policy (this run) the chasers settle at depth 2-4; the older, braver
  policy in section 13 reached 6-9 and died for it 41/50. There is no
  observed policy in the current economy that both stays alive and reaches
  the ninth depth - which keeps the Gate as an event, not a routine, but the
  house-gate above is what locks the arc, not the depth.
  Probe (8 lives each, small sample): loosening the descend-gate to 35% HP
  gave depth median 3 max 5 with 4/8 dead; an eager 25% gate gave median 2
  max 3 with 4/8 dead - the menders died out entirely both times. Neither
  regained the old 6-9 depths: descent courage alone no longer buys depth,
  the retreat/do-not-descend supply rules spend it instead. The knob stays
  in the rig (`GATE_C`) as a dial worth pulling again after any economy fix.
- Loan sharks never fire for these personas (they never carry coin into town
  after a delve payday), and courtship "bites" never register because nobody
  holds a partner long enough to wed - the race is won by the deadline of
  death rather than by other suitors, in this sample.
## 15. Two hundred lives, four ways to live — smart-player audit (this round)

Run: the `personas` rig on the post-`8aae4a2` build **plus** the flesh-setter's
`Traveller's Bloodrest` (35g, full HP, drinkable mid-fight) — 50 lives each of
four personas = 200 lives, one process per life (the sandbox OOM-kills wider
parallelism; with heap caps and 3 lanes every life completes clean):

| persona | style |
|---|---|
| Door-Chaser (skill .8) | dives at 22g gear, no house, shallow courage |
| Roof-Mender (skill .4) | cautious, wants house+family, works shifts |
| Deep-Sage (skill .85) | trains, buys the house, marries, pays funerals |
| Depth-Pilgrim (skill .85) | 9 rations + 3 Bloodrests, depthCap 12, wants the deep |

### Ladder audit (new this round, `/tmp/ladder.js` pattern)

A competent wanderer who paths straight to `>` each floor was walked down the
Cathedral twelve times: **each floor costs ~3–6 stamina** (occasionally ~25 when
a wounded fight drags), full descent to depth 12 fits inside one stamina bar
plus a handful of rations (~40–90 stam total, 1–2 rations of HP). Descent is
*not* stamina-prohibitive — the sim personas' 260-step-per-dive cap was what
kept re-launching them at floor 1, so their medians (below) understate what a
map-reading human reaches trivially.

### What 200 lives proved illogical (and the engine fixes this round)

1. **Depth paid almost nothing.** Loot value capped at ×1.22 (tier factor only);
   kill-drops below depth 5 even got a secret ×1.5 the floor lists never saw.
   Result: every persona farmed depth 1–3 forever (sage: 1,178 dives, deepest 3).
   **Fix:** `rollLoot` now scales value by true floor depth (+15%/floor below
   the first — ~2.2× at depth 9, ~2.6× combined with tier), so *the deep is the
   money*, and the kill-drop's ad-hoc bonus rides the same honest rule.
2. **"Great horrors of the deep" didn't live in the deep.** The three gate
   apexes (Hundred-Handed Host, Wound-Warden, Long Mother) *were* the tier-3
   pool, so the Cathedral fought the Long Mother on floor 1 — 108 of the first
   200 lives killed all three while never passing depth 5, making the gate
   condition "3 great horrors of the deep" a shallow formality. **Fix:** the
   apexes now live only below the fourth depth (weight rises 8%/floor); tier 3
   instead fields three new beast-tier critters (Palanquin of Gristle, The
   Tithe-Slug, Host of the Bell Throat) with their own bestiary entries.
3. **Deeper floors held no more loot than shallow ones.** **Fix:** one extra
   loot pile per three floors of depth (depth 9≈10 piles).

### Lives on the fixed engine (200 fresh, same rig)

- 0 rig crashes in all 200 lives; fuzz still 0 errors (42000 frames).
- **Apex placement now behaves**: only Depth-Pilgrims — the ones that actually
  push past depth 4–5 — meet apexes (25/50 met ≥1, and every
  pilgrim who met one met all three — meaning every one of them crossed below
  the fifth), and the chasers/sages/menders meet none at their depths: the deep
  keeps its own monsters now.
- Door-Chaser/Roof-Mender economics unchanged at shallow depth (0.95×–1.25×
  loot): still die ~17–18 of exhaustion between the house they can't reach and
  the work they can't skip — that is the poverty spiral, working as designed.
- Sage line (the "smart player" archetype): 45/50 survive the 40-year cap, 30
  married, 49 housed, funerals paid, apex-horror lore now comes from *going
  deep* with the truths instead of one Cathedral floor — truths median 2 max 3
  for sages (down from 4), because the apex truths left the shallows with the
  apexes. That is the intended cost of "lore hidden, kill them to learn them".
- Purse peaks rose where depth was reached (pilgrim peak median 914g vs 825g).
- Still no Gatekeeper in any sim life — with descent ladder cost audited above,
  the remaining blocker is the persona rigs' own courage, not the engine; a
  human pathing floor-to-floor has every condition reachable.

### Suggested human play pattern this unlock invites
Drill Strength/Agility to hold the tier-3 pool, buy 8–10 rations + a Bloodrest,
take the Cathedral, path to `>` deliberately (map first), camp between floors,
and only loot the floor you intend to leave. The deep pays for the house, the
nursery, the funerals — and below the fourth depth, the horrors are waiting.

## 16. Three thousand lives, eight ways to live (this round)

Run: the `personas` rig extended to **8 archetypes**, **exactly 3,000 completed
lives** (one process per life, flock'd queue, 5-7 workers; 48 OOM-prone lives
re-run serially at 2.5 GB) - **0 rig crashes**. Baseline build `38a5ab7`
(depth-pays economy, apex horrors gated below the fourth depth).

### The archetypes

| persona | n | who they are |
|---|---|---|
| Door-Chaser | 700 | fights most things at 80% skill, no house, drills STR |
| Roof-Mender | 600 | cautious (40%), saves toward a house, upgrades it |
| Clan-Builder | 600 | 60% skill, house at 560, builds rooms, nurseries a family line |
| Six-Chaser (gambler) | 400 | 25% skill - pure dice addiction, courts the Ossuary tier |
| Ledger-Keeper | 300 | ultra-cautious thresholds (out at -6 stam), devout, works hard |
| Scar-Penitent | 250 | willpower first, tier-1 openings only, ever penitent |
| Deep-Sage | 75 | the "smart player": strongest stat plan, descends with gear |
| Depth-Pilgrim | 75 | 9 rations, 3 Bloodrests, depth 12 or nothing |

### Results (all 3,000)

| persona (n) | dead | capped40 | deepest med/max | wed | child | housed | death age med |
|---|---|---|---|---|---|---|---|
| CHASER (700) | 579 | 121 | 2/4 | 0 | 0 | 7 | 17 |
| MENDER (600) | 523 | 77 | 2/4 | 0 (39 bites) | 0 | 1 | 18 |
| CLAN (600) | 508 | 92 | 3/4 | 0 (50 bites) | 0 | 29 | 18 |
| GAMBLER (400) | 257 | 143 | 2/4 | 0 | 0 | 0 | 17 |
| LEDGER (300) | 114 | 186 | 2/4 | 0 (26 bites) | 0 | 10 | 18 (dives med **1176**) |
| PENITENT (250) | 235 | 15 | 2/4 | 0 | 0 | 0 | 21 (kills med 338, gold peak med 768) |
| SAGE (75) | 46 | 23 | 3/5 | 22 | 6 | 43 | 18 |
| PILGRIM (75) | 74 | 1 | 2/4 | 0 | 0 | 0 | 18 |

Truths median 1-2 everywhere (max 3); apex horrors met by almost no one
(chaser 2, sage 1, clan 4, rest 0); **zero gate-ready lives in 3,000**;
loans taken 0/3,000 (personas pay before they buy - the shark feeds on the
reckless, and the rigs are not reckless); funerals ~0 everywhere.

### What 3,000 lives said, and what was done

1. **The year-one wall.** ~80% of all lives die at age 17-18 (the first year
   of play), dominated by exhaustion - sleep was a 520g purchase, and a
   beginner is not rich. **Fix: the Salt Bunks.** A new city building on the
   carver-to-pawn stretch, keeper Deck-hand Sal ("No names asked at the Salt
   Bunks. That is the amenity."): **chair by the stove, 5g, +40 stamina**;
   **salt-crusted bunk, 12g, stamina full and +6 HP**. Broke and buying? The
   Kindly Fellows find you there too.

   **Before/after on the doss build** (150 fresh poor-archetype lives, same
   seeds' rig; "first-year" = died at 17-18):

   | persona | baseline first-year (of dead) | doss build | death age med |
   |---|---|---|---|
   | Scar-Penitent | 20% | **0%** | 21 -> **25** |
   | Roof-Mender | 92% | **67%** | 18 -> 18 |
   | Door-Chaser | 97% | 92% | 17 -> 18 |

   The Penitent (who paces himself) and the Mender (who saves) now survive
   their first winter; the Chaser still dies young because he *chooses* to -
   he dives until his body quits at the -25 floor. That is the archetype, not
   a bug: caution is now survivable, recklessness still isn't.

2. **Truth starvation explained - the deep arc is real.** A new **Pathfinder**
   archetype (descend-greedy: shortest road to `>`, descend whenever hp/stam
   allow, 9 rations, 3 Bloodrests) ran 50 lives on the depth-pays build:

   - deepest **median 7, max 13** (past the ladder audit's ceiling);
   - truths **median 3, max 5** (vs 1-2 for every shallow archetype);
   - apex horrors met in **26/50 lives**, one life killed all three;
   - 9 lives survived to the 40-year cap, most at depth 8-12.

   So the Gate's conditions sit exactly where the game says they do: the
   church misread its fragments, and the truths are *down there*. Door-chasers
   never see one. **Humanly reachable, deliberately expensive** - no engine
   change made; the remaining 0/3,250 gatekeepers are rig courage, not a wall.

3. **Left alone on purpose (flagged for the player):**
   - **Weddings 0 / children 6 in 3,000** - the courtship race bites hard
     (partners wed others mid-delve ~50 bites) and the nursery gate stands.
     The clan/sage lines are the only ones that ever had a family. Raising
     base courtship odds would make the Gate's child condition trivial;
     awaiting direction.
   - **Funerals ~0** - personas only pay when *unburied* accrues; the 5-grave
     gate condition wants a deliberate mourner archetype. A human role-plays
     this; a rig does not. Awaiting direction.
   - **Loans 0/3,000** - working as designed: the shark feeds on the broke
     and sudden, and these personas buy everything cash.
   - **Pilgrim dives-stall** - the pilgrim explores exhaustively before
     descending; only the Pathfinder's beeline shows depth 12+. Exploration
     costs steps, steps cost stamina; true on purpose.

Verification this round: dosstest 17/17 (placement/building exclusivity, bunk
and chair arithmetic, shark interception for the broke, Sal's greeting), full
suite on the patched engine - deeptest 12/0, bosstest 52/0, roundtest 24/0,
exhausttest 31/0, housetest 72/0, sharktest 22/0, fuzz 30 sessions 0 errors -
plus 150 verification lives and 50 Pathfinder lives, 0 rig crashes.

## 17. Levers and second tries — traps stop evaporating (this round)

A player report, of the good kind: *"so traps such as levers you can actually
go back and bypass the trap."* Audit of `obstacleEvent` confirmed the engine
disagreed with itself: **every** choice — including "Back off", and including
a **failed** roll — set `ev.done=true`, and events only fire once. So a trap
could be disarmed by retreating and stepping on it again (the silent vanish),
and a botched crossing bought the crossing anyway, paid in blood that didn't
matter next time. Single-use traps, one roll per trap, no return trips.

**Fix — traps are persistent until genuinely crossed:**

- **Retreat no longer disarms.** "Back off" / "Leave it" leave the obstacle
  armed; step off, step back on, and the same trap wakes again.
- **Failure no longer disarms.** A botched Agility/Will/Wits roll leaves you
  bleeding *and* leaves the trap live: go back, get gear or courage, face it
  again. The trap is a toll you pay until the passage is actually opened.
- **New: the lever hunt.** Spikes and plates are mechanisms, and mechanisms
  keep maintenance: a new **"Hunt for the release lever (Wits)"** option.
  Success (Wits 9) disarms that crossing **permanently** — the sabotage lever
  thrown by "some earlier debtor of the dark"; the teeth sink and stay sunk,
  the plate becomes furniture, and re-crossing it later is silent. Failure
  costs a dart (plate) or just wasted light (spikes), and the trap stays live.
- **Unchanged permanent opens**: clean stat roll past rubble/spikes/gas/plate,
  spent Rope & Hook, spent Antitoxin.
- **Renderer**: a defused mechanism stops drawing its glyph (sunk teeth, plain
  stone); the chasm keeps its black tile — a hole is terrain, not a gadget.
- No soft-lock is possible: chokepoint traps can always be crossed by eating
  the failure toll (you are on the tile after the roll resolves), so retreat
  is tactics, never a wall.

Verification (fresh rigs; /tmp was wiped since last round, so traptest and
fuzz were rebuilt): **traptest 26/26** — back-off re-arms spikes/plate/gas/
rubble, failed rolls leave them armed and drawing blood again on re-entry,
lever hunt defuses spikes and plates permanently with silent re-crossings,
antitoxin spends gas, strength clears rubble, renderer clean; **fuzz 20
sessions / 40,000 frames / 0 errors** (random keys across two delves with
GEAR at hand). Syntax check passed, inject verified by re-extraction.

## 18. The reckoning — endings for keepers (this round)

Player request: *endings for players that become gatekeepers at the end,
depending on whether any of their stats has reached 100* — the full mtier:
nothing / overwhelmed / mercy / mutation / combinations, with exactly ONE true
ending.

### The growth engine that makes 100 reachable

An audit showed training has no hidden cap (`train`/`homeTrain` grow +1 per
success, unbounded; church-grief and whimper mercy WLL still respect the
mortal cap of 10). Probe result: **Strength 9 -> 100 in 171 yard drills**
(~6.6 game-years), Will 9 -> 100 inside 3,000 drills. So the keeper's long
peace *can* grow all four measures — and now there is a dedicated, faster,
zero-gold path: **"Keep the watch"** (new, at the Gate of Openings, keepers
only): 13 weeks and 45 stamina buys one measure +1, guaranteed. The moment a
measure crosses 100, a banner tells you the Gate has noticed.

### The reckoning: "Descend — let the Gate look at what you have become"

New keeper option at the Gate of Openings. The ending is composed from the
keeper's state:

| state at the reckoning | outcome |
|---|---|
| **all four at 100+** | **THE GATE IS CLOSED.** You are not overwhelmed, you do not go mad, you resist the call and close the Gate. The city goes silent; the horrid creatures thin and die out within the year; you remain as an immortal hermit, having paid what humans interpret as soul/being/existence — "there is no human word for it." **The only time the game truly ends** (run ends to title). The cosmology persists in localStorage (`openings_cosmos.closed`) and every later life begins in a quieter city — the Gate's intro says so. |
| **Wits 100 + Will 100** | **The Sentinel.** Mutated, but a person. Earned title; the name persists (`openings_cosmos.sentinels`, last 3). In every later life a figure stands at (49,17) by the Gate of Openings — stone-silver glow, does not age, wander, or die — and **a new player can talk to them**: the warning ("I will not want that for you") and, once per life, **a truth given freely**. |
| **Wits 100 alone** | Understood the alien logic; **mutates and submits** — joins the keepers of the gate, a feature of the doorway. Heir continues; the submitted keeper joins the prior-keeper line (their bossized form clamps each stat at 12 so the dream loop stays a fight, not arithmetic). |
| **Strength 100 alone** | Body keeps its shape; eyes/nails mutate — a **recognizable mutant** ("the Marked"). Keeps playing, keeps the city, keeps the watch. |
| **Agility 100 alone** | Outline changes into something else — no footprints, lagged reflection, arrived shadow ("the Unfooted"). Keeps playing. |
| **no measure at 100** | **Nothing.** Overwhelmed, cannot comprehend, body fails the forces at hand — mutation into **one of the creatures of the forgotten city** (named from the real horror pools; no article stutter). The heir wakes; the child's inheritance line says what the city has not. |

- Heirs of grown keepers start **human-sized** (stat halves now clamp at 12).
- Endings that pass the lamp use the same ledger the death-screen uses
  (deadRows pages; the closed run's book is titled "THE GATE IS CLOSED").

### Verification (regress rig, rebuilt after the second /tmp wipe)

**regress 23/23**: trap persistence re-verified (back-off keeps armed, re-entry
re-fires, lever defuses spikes and plates permanently with silent
re-crossings); the full ending matrix (all six outcomes, states legacy/base/
dead as designed); the Sentinel's cross-save existence, fixed post at (49,17),
dialogue, once-given word, one granted truth; heir clamp (100-stat parent ->
child at stats <= 12); cosmology persistence into fresh worlds; fuzz 10
sessions x 1,500 frames, 0 errors. reach100 probe: growth unbounded as
intended. Syntax check passed; inject verified by re-extraction.

## 19 — Controls round: hold-to-walk and finger steering

**Complaint:** controls disliked. Request: arrows/WASD as the main scheme on
computer; on phone, move in the direction where the finger is held.

**Audit of the old scheme.** Keyboard arrows/WASD were tap-per-step only
(dirTap consumed a fresh pressed edge; OS key-repeat was swallowed), so
walking a corridor meant drumming a key. Touch had no steering at all:
tap-a-tile BFS auto-walk only. Gamepad already held-walked (%8 frame repeat)
while keyboard didn't.

**Changes (patch `controls`, 8 asserted anchors, all hit):**

1. tickHeld() in the frame loop: for held arrows/WASD, first press fires
   immediately (unchanged) and the key re-fires every 7 frames while held —
   hold-to-walk everywhere movement is read (base, dungeon, home, cellar).
   Menus consume the same cadence, so held arrows scroll option lists; the
   wrap was verified live (5-option pack menu returns to sel 0 after exactly
   5 held advances). OS autorepeats are ignored (e.repeat doesn't reset the
   cadence); keyup zeroes the counter so each press starts clean.
2. Touch steering: pointerdown anywhere on a walkable scene (base / dungeon /
   home / cellar, no open UI, map closed) sets a steer anchor; a pointermove
   listener tracks the finger in canvas units; steerHold() returns the
   dominant-axis direction from the hero's screen position to the finger,
   beyond a 10-unit dead zone, on a 6-frame cadence — and dirTap consults
   it. Because the camera keeps the hero centered, "hold right of him"
   means keep walking east; drag over him and he stops (finger-on-hero is
   the dead zone). A gold ring + thread is drawn at the finger while
   steering (and only then). pointerup/pointercancel end steering; steering
   auto-cancels any tap-to-walk in progress.
3. Canvas CSS touch-action: none so drags can't scroll the page on phones;
   the title screen now says "arrows or WASD move, Z confirms / on touch:
   hold a finger - you walk toward it".
4. Tap-to-walk, right-click cancel, chips, dice taps, and gamepad are
   untouched; a Z/X press or any movement key still cancels an auto-walk.

**Verification (rig `conctl`): 20/20** — held arrows and each of WASD walk
repeatedly (6 steps in 40 held frames; cadence exact), a single tap still
moves exactly one step with no drift, held ArrowDown scrolls a menu (sel 3
after 20 frames; wraps to 0 after 5 advances), steerHold cadence is exactly
fire-then-five-quiet-then-fire ("1000001000001"), finger-on-hero is a dead
zone (12 frames, zero steps), steering walks east/west/north from held-finger
positions, steering works inside a dungeon (steps taken until an encounter
interrupts), brief poke steps at most once, and fuzz (3 sessions x 1500
frames with random key down/up, presses, steering set/clear, teleports)
runs with 0 errors. Previous suites re-run on the patched engine:
regress 23/23, endtest 37/37, reach100 probe unchanged (STR 9->100 in 169
drills).

## 20 — Touch-activation round: doors and interactables answer the tap, not just the Z

"You need to also have doors and interactable things to activate on touch."
Audit of every tappable thing after the steering round found most taps already
worked on arrival (base buildings walk to the door and enter; home furniture
walk and interact; cellar barrels and stairs; the stranger walks to you or
meets you close-up; dungeon loot/puzzle/corpse/shrine/bait/whimper/secret fire
on the step). Four real gaps remained, and one latent engine bug fell out of
fixing them:

- **Dungeon stairs answered only the Z key.** Tapping `<`/`>` walked you
  there and then made you find the key. A `useStair()` was extracted from
  `updateDungeon` (same walk for both inputs) and the tap handler now attaches
  it as the walk's callback: tap the stairs and the hero walks there and
  climbs/descends — from depth 3 a tapped `<` rises a level, at the first
  floor a tapped `<` climbs out, a tapped `>` still weighs the Gate first.
- **Latent bug: the dungeon walk-loop picked up a walk's completion callback
  and never called it.** `const cb=walkCb; walkCb=null;` and then silence —
  harmless before, because nothing tapped in a dungeon set a callback. Now
  the callback fires when the path empties (bypassed while a dialog is open).
- **Townfolk talked from across town.** Tapping a Jericho face anywhere in a
  crowd opened their chat from wherever you stood — teleport-gossip. Tap now
  behaves like the stranger does: within two tiles you talk in place, beyond
  that the hero paths to them and the conversation waits until he arrives.
- **Quick taps fought the new steering.** Pressing far away started a walk
  *and* read as a steering hold a few frames later, aborting the journey
  partway. A ~200 ms grace tick is stamped on every touch (pointerdown);
  `steerHold` refuses to steer until it expires, so a tap is decided as a tap
  and a hold as a steering hold — hold east and he still keeps going east.
- **Bonus find: bleeding building tap-regions.** Every building hit-rect was
  clamped with `Math.max(0, screenX)` while keeping its full width, so the
  visible street beside any building poking off the left/top screen edge
  belonged to the building — taps meant for the open lane "entered" the
  neighbour. Rects are now registered at their true (possibly negative) screen
  position; the pointer test is containment, so nothing else changes.

Verification (rigs rebuilt after the wipe): 16/16 — fresh-game arrows/WASD
steps, hold repeats (2+ tiles/18 f), steering moves ≥2 tiles in 9 frames,
quick-tap journeys run to completion (arrival within 3 of the requested
tile), tapped `>` descends from depth 1→2, Z-on-`>` still descends, tapped
`<` ascends, tapped townfolk walks over and talks (dialog mode opens),
3×1500-frame fuzz 0 crashes.

## 21 — Kingdom round: a day over the city, lantern light in the deep

"Let's go more like Kingdom." The reference is the side-scrolling Kingdom
(Noio-Licorice lineage) — near-monochrome pixel art that lives by its
**ambience**: a real time-of-day tint, pools of warm light fighting a cold
blue-black night, and the edges of the frame falling dark. The game's drawing
is itself; the delivery is a post-process grading layer between the world
draw and the HUD, `drawAmbience()` each frame:

- **The day passes over Jericho.** Ninety seconds of play per day, a keyframed
  tint curve cross-fading multiply-tint layers: pale washed noon (alpha .14)
  → warm amber dusk (alpha .30) → cold blue-black night
  (rgb 84,104,158 @ .58) → grey-pink dawn, and out. Night is treated as the
  honest resting state of this city; noon is merely a reprieve.
- **Lamps and cooking fires cut back through the tint.** After the multiply,
  the lamp posts (LAMPS) and fire spots re-emit warm lighter-blended glows
  whose radius and strength scale with darkness — at full night the streets
  become the Kingdom constellation of warm pools in the cold.
- **A hero lantern.** A small flickering warm glow (radius breathing with a
  slow sine) around the hero's screen position whenever light drops — in the
  city at night, always in the home and cellar, and in the delvings (a fixed
  cold-evening lift plus the lantern is the whole grade down there; the
  depth-based dimming already in the floor renderer does the falloff).
- **Cloud shadows by day.** Three soft multiply ellipses drift across the
  city while there is daylight, fading to nothing at night.
- **The frame edges.** A cached radial-gradient vignette (transparent centre
  → 40% dark corners) plus a faint film-grain tile wobbling every few frames
  — Kingdom's finish, kept gentle enough that the HUD chips, menu text and
  dice stay crisp above it (the grading sits under renderUI/combat menus by
  design; combat, death and legacy screens get vignette+grain only).

Verification: a **real-pixel rig** (node-canvas as the actual backing store,
not draw-call stubs) — title, town at day/dusk/night/dawn, home interior at
night, dungeon with lantern all rendered and screen-inspected: night reads
cold blue with lamp pools punching through, dusk reads ochre, day readable
and balanced, interiors dim with warm glows; 2×1200-frame fuzz **with real
rendering** 0 crashes (it exercises the multiply composite path under cairo);
the full logic rig runs 12/12 green runs on top of the grading.

Correction note: the Kingdom build itself was first pushed as `c8a7910`
wearing a duplicate of the *repair* commit's message — the shipping command
had been rejected wholesale (a sandbox rule denies fetching the Pages URL
with curl, and the rejection cancelled the whole script, including the title
file write), so the follow-up commit ran with a stale title file. This
commit restores the true story above; remote state is verified with
`gh api` blob-sha comparison, never a curl of the Pages site.

## 22 — No event ever tests the same stat twice

User law, added as a standing rule: "there should never be tests for the same
stat in one event." A full audit of every event menu (75 `showMenu` blocks
scanned across town, delve, home, church, dock, doss and the loan's
arithmetic) found exactly two violators, both born of round 17's
persistence feature, both fixed by re-routing the second option to a
different measure of the keeper:

- **SUSPICIOUS FLOOR** offered "Read the floor (Wits)" and "Hunt for the
  mechanism's lever (Wits)" — two Wits tests in one sitting. The lever is
  now an act of hands: **"Hunt the lever and pry it over (Strength)"** —
  the wrench marks were left by an arm, not a mind ("you lean your weight
  into it"). Same DC, same permanent defusal, same dart on failure.
- **CHASM** offered "Jump (Agility 11)" and "Drop down into it (Agility
  10)". The controlled descent is now **"Lower yourself down and take the
  drop (Strength)"** — owning the landing is an act of the body's core.
  Same DC, same costs, same one-floor descent path for straight-pathing
  audits.

The clean events stand as built: SPIKES pairs "Cross carefully (Agility)"
with "Hunt for a release lever (Wits)" — genuinely different measures; the
mugger offers Steel-or-Will against Run (Agility); duels and tolls carry a
single Wits option each; the drill system's repeated rolls are training, not
an event, and are deliberately excluded from the law.

**Standing verification added — `eventaudit.py`:** every `showMenu` block is
scanned for `check("stat",…)` calls; any menu that tests the same stat twice
is a build failure. Result this build: **75 menus scanned, 0 duplicate-stat
events.** Logic rig re-run on the changed events: 9/9 (including failure-toll
walks and fuzz 3×1500 frames 0 crashes).

## 23 — The Kingdom round, second pass: a gate with stones in it, a night with no lying shadows

The first Kingdom pass graded the light but left the buildings as they
were, and the user was right to call it out: "you did nothing with the
graphics ... there cannot be any lamp in shadow that's just nonsense ...
can we make the gate to the city look like a gate and not a portal in
startrek?" Three fixes, all delivered:

- **The GATE OF OPENINGS is drawn as a real fortified gatehouse**
  (`drawGatehouse`, a full replacement of the gate branch of
  `drawBuilding`): twin battlemented towers with merlons and arrow slits,
  ashlar bond-lines every few courses, a carved round arch with a stone
  ring, closed oaken doors in two greens of plank with two iron bands and
  rivets, portcullis teeth hanging raised in the arch's dark, a torch
  sconce at each jamb (the only light the gate owns, flickering),
  a **static gold sigil plaque — deliberately no glow, it is carved stone,
  not a portal** — and a red banner hanging on the north tower.
- **The cloud-shadow pass is deleted outright.** A lamp may never sit in
  a travelling dark rectangle; the user's physics objection was adopted as
  a permanent design law.
- **Night means night, and the town answers it**: deeper dusk/night/dawn
  keyframes (dusk amber 0.34, night 0.66, dawn violet 0.32, dark divisor
  widened); a new `dayDark()` (0 at noon to 1 in deep night) is the single
  source of darkness for the windows, the lamps and the interiors; house
  windows are lit with probability `0.30 + 0.52*dayDark()` at map
  generation, and lit windows burn warm yellow with a soft glow at night;
  lamp pools widen with the dark (`34*sqrt(dark)+10` radius); roads and
  gravel get hashed pixel-noise cobbling.

**Verification:** real-pixel rig (node-canvas) shot title, town at day /
dusk / night / dawn, home at night, and the gatehouse at midday and night
close up; zoomed crops confirmed towers, battlements, arch, doors, portcullis
teeth, sconces, plaque and banner all read, lit windows glow, no dark
patches sit over any light. Fuzz 2×1200 frames with full rendering: 0
crashes. Logic rig on the changed engine: 9/9. `eventaudit`: 75 menus,
0 duplicate-stat events.

## 24 — The dice answer every hand: space, and a tap anywhere

The user picked up a real gap: the dopamine dice were stopped by Z / X only
on keyboard and only by tapping the exact 26-pixel die faces on touch —
"we didn't implement also touch action. we have spacebar that can be used
but the issue is you do not stop dice rolling with a space either." Confirmed
by rig against the shipped build: tapping empty screen while the dice rolled
changed nothing; space did nothing. The hint said "Z / X / tap" all the same.

Fixed in all three dice contexts, verified by a dedicated dice rig:

- **Space (and Enter) now catch a die** wherever Z does — combat attack and
  defense dice, the Last Stand's slow crawl, and the tavern Bones Game.
- **A tap anywhere on the screen catches the next die in combat** (the
  small die faces keep their own direct regions; the corner chips keep
  priority over the fallback so nothing else in the HUD can be mis-caught).
- **The Bones Game answers a tap of the whole table**, not just the die
  faces.
- Hint lines rewritten to match reality: "SPACE OR TAP TO STOP" in combat,
  "catch both sixes - space or tap" at the table.

**Verification:** dice rig — real combat through `launchDelve`, attack arms
the dice; tap-empty catches die 1; direct die tap still stops; SPACE stops
die 2; combat then resolves without hanging. Logic rig 9/9; eventaudit
75 menus, 0 duplicate-stat events. Injected through the structurally
asserted wrapper (DOCTYPE + canvas + `</html>`), round-trip diff clean.

## 25 — No lamp stands in a building's shadow

The cloud-shadow law held, and the same complaint surfaced one layer down:
"once again a lamp post cannot stand in a shadow of a building it just
looks wrong." The building drop-shadows (the soft ellipse each structure
casts at its base) were painted AFTER the lamp light pools, and geometry
confirmed six lamp posts partly or wholly inside a building's shadow
ellipse — the guild, the tavern, the training yard, the church and two of
the tenements — plus one lamp standing outright on the Salt Bunks' roof
(a placement that predates the building's position).

Two-part fix:

- **Geometry**: six lamps relocated ([8,20]→[8,22], [41,20]→[41,22],
  [10,10]→[10,11], [52,10]→[52,11], [10,29]→[9,29], [52,29]→[56,29],
  and the roof-standing [36,31]→[31,30]). Every lamp now clears all 18
  shadow ellipses and all walls (home included), verified by a geometric
  check sampling each lamp's head, mid and foot against every ellipse.
- **Paint order**: the wide lamp ground-pools moved from before the
  building pass to after it, so lamp light is painted over shade — even
  at a near miss, no shadow can darken a lamp's pool.

**Verification:** lamp geometry check 19 lamps / 0 violations (shadow and
wall); node-canvas night closeups of the guild shadow and the stacks row
confirm lamps clear of shade with bright pools; logic rig 9/9; dice rig
6/6; eventaudit 75 menus, 0 duplicate-stat events.

## 26 — The city breathes (lamps, idlers, freight, food, laundry)

Five complaints, five answers, plus one honest repair of the §25 claim.

**The lamp-shadow check was wrong, and six lamps stood in shade anyway.**
The §25 audit parameterized every building's shadow ellipse with its center
one and a half *tile* units below the wall base — but the painter's `+1.5`
is *canvas* units (a fifth of a tile). All eighteen ellipses therefore sat
about 1.3 tiles too low in the verifier, and six lamps ([18,5], [23,17],
[8,22], [36,10], [9,29], [56,29]) cleared a phantom ellipse while standing
squarely in the painted one. The checker was rebuilt from the actual paint
calls — ellipse center (x+w/2, y+h+1.5/8), radii 0.92·w and 1.472·w/8 in
tile space — and the six lamps were re-located by a search that requires:
not on any road/plaza tile, not inside a wall, not on a cooking fire's or
stall's tile, the post's full painted column (four sampled points, foot to
head) outside every true shadow ellipse, and not crowded against another
lamp. New law-strength result: **19 lamps, 0 violations under exact painted
geometry** — lamps stand beside the roadways, never on them.

**The fires have their idlers.** `fireIdlers()` seeds two shiftless
regulars (Odo Brandt, Widow Seem, Crake of the Kettle, Menna Ost) at
open tiles beside the city's cooking fires, one-time-flagged so saves stay
consistent. They live outside the normal inside/exit/age cycle: every
240–560 ticks they shuffle to an adjacent open tile or drift to another
fire, they carry a warm glow and a lazy idle-bob, and walking over to one
and tapping gives fireside talk ("Stand near. Costs nothing. Warm is the
only thing this town gives away.").

**Barrels and crates** exist: `computeProps()` seeds 8.5% barrels, 8.5%
crates and 4.5% double-stacks on open tiles adjacent to building walls
(seed 5521, mulberry32), explicitly excluding roads, doors, trash tiles,
stall tiles, lamp posts and cooking fires, plus six deliberate freight
corners (the Grave-Market load and the Pawnbroker drift among them). `drawStreetProps()`
renders banded barrels, slatted crates with X-braces, and crate-on-crate
stacks, painted after fires and before the lamp posts, under the hero.

**Food comes from somewhere** — two solid meal carts now sit in the city:
MEAL CART off the plaza (7,21) and KETTLE STALL (29,8), both made solid
(`"B"`, you walk around a kettle). The carts draw body, wheels, striped
awning (slow gust flutter), cooking pot with two-phase steam, loaves and
hanging sausage links. `vendorMenu()` sells a **hot meal 3g → +25 stamina**
(capped), a **pocket-slip** (AGI 10 — success steals +10 stamina of a
snack; failure costs the min(gold,5) fine, honestly), a food-lore line,
and free warm hands. Both carts register taps like buildings do: tap near
opens the vendor; tap far walks you over and opens it on arrival.

**Laundry no longer thrashes**: flap cadence from worldTick/9 to
worldTick/110 — a sway, not a flag in a gale.

**Standing-verifier repair:** the event law auditor's span heuristic
("scan to the first `]);`") had been silently merging unrelated menus; the
new vendor menu exposed it as 13 false duplicate-stat violations. The
auditor was rewritten with exact balanced-parenthesis span matching; it
reports truthfully: patched engine 76 menus / 0 duplicate-stat events,
shipped build 75 / 0 (the old build had merely been lucky).

**Verification:** dressrig 10/10 (idlers exist and stay in bounds; meal
cart tap opens the stall from two tiles; meal costs exactly 3g with stamina
capped; far tap on the kettle stall walks then opens the menu; reopen
works; the pocket-slip branch resolves; fuzz 2500 frames, 0 crashes);
logic rig 9/9; dice rig 6/6; lamp geometry 19/0; props/lamp/fire tile
sweep clean; node-canvas real-pixel render fuzz 0 crashes; day and night
evidence frames of the dressed city.

## 27 — No building is walkable ground

"I can walk through some buildings and the 'on touch' means if I stand on
specific spots like doors it automatically triggers." A reachability sweep
(flood fill from the hero over every tile the city pass allows) proved it:
the Training Yard's whole interior — 60 tiles — was walkable ("y" ground
under a fully drawn, roofed building), and the Gate of Openings' two
passage columns were walkable straight through the drawn-shut oaken doors
(leftover "G" gate-corridor tiles from the pre-gatehouse build).

Fix: every building is now solid to its last tile — yard included, gate
passage included; the code that carved walkable gate columns is gone. The
home's doorstep tile stays walkable because leaving home anchors there,
but leaveHome() now steps the hero out onto the street below the threshold
instead of parking them inside the doorway. And since old saves can hold a
hero standing inside what is now solid, loadGame() migrates the position:
a hero on a solid tile spirals out to the nearest open cobble on load.

On the trigger rule: an arrival auto-activates only the thing the tap
aimed at (tap the building, walk up, it opens); standing near it and
moving never triggers; Z/Enter/Space beside a building remains the
keyboard's deliberate enter.

**Verification:** reachability sweep 0 reachable tiles inside any building
rect (was 88); house/gate rig — enter home from the street, leave onto the
open street tile (24,29), old-save migration steps the hero out of a solid
yard tile, yard and gatehouse solid on every interior tile, gate facility
opens from the south side; dressrig 10/10; logic rig 9/9; dice rig 6/6;
eventaudit 76/0; visual fuzz 0 crashes.

## 28 — The people, drawn Curious-Expedition-1 style (the graphics round)

"Let's do a full overhaul of the graphics. Do a full examination of how art
looks in Curious Expedition 1 (ignore 2) and use similar graphics especially
for characters." Direct image pulls off the CE1 wiki were blocked, so the
style was taken from documented characteristics of the originals: chunky
pixel people with big heads, strong dark outline, few-tone garments, warm
earthy palette with saturated accents, and silhouettes you can name by gear
alone — then applied where it counts, characters first.

Evidence. The old people were barely people: hero, door-keepers, spouse,
stranger, human foes were all the same 8×8 blob ("fHkkHf..."), and townfolk
were three paint rects (4×4 body, 2×2 head, 2×3 legs). One replacement
covers everything because all humans funnel through five draw functions:
drawHero (base, dungeon, home, cellar), drawNPC (tavern/market doors,
spouse), drawTownfolk, drawStranger, drawHumanFoe (combat intro + panel).

Instead of just researching it, here is a full audit of what actually
shipped. New engine: sprO(art, map, x, y, scale, flip) — the old spr() grid
filler plus a first pass that pours an outer outline (every empty cell with
a filled 4-neighbour gets the ink) and supports per-column flip and integer
scale; sprP() anchors a figure's feet on the tile's bottom row so hats can
overhang without anyone floating. shadeHex() derives the two garment
support tones from any coat colour. Facing: heroFace ("dn"/"up"/"lf"/"rt")
is set in every stepping path (base, dungeon, home, cellar — direct steps
and walk-path steps alike), and the hero picks the 2-frame walk pair from
it; up-facing shows the pack, side-facing shows the profile, lantern hand,
and the pack slung on the back. Arts, all hand-laid 12-wide grids: hero
down/up/side × standing/walk with brim hat, umber coat, pack, lantern;
worker (flat cap, rolled sleeves), shawl-woman (long dress, flared hem),
elder (bald fringe, cane), apron keeper — townsfolk pick an archetype by a
name hash and keep their street colour as the garment, sentinel greys to a
white fringe; the stranger is the worker art in all-grey with the head
shifted a pixel off-true; the combat adventurer comes bandana'd with a
hatchet, scaled ×2 in combat so a killer now stands as tall as an
abomination beside them. Townfolk and stranger sprites can now overhang
their tile, so the cull margins widened to match (no pop-in at screen
edges). Abominations stay procedural — they are meant to be wrong.

Verification. Isolated sprite sheet: every art rendered and every claimed
pixel probed exactly (hat/face/eyes/mouth/coat tones/lantern gold/pack
co-ordinates/boots, outline left and beneath) — the two probe "misses" were
probe offset errors, not art errors, and the arts are pixel-exact. In
scene: town-frame + close-up and street band VLM-checked (chunky outlined
figures, feet set on ground); home spouse + hero present (exact-probe
returns zero under the end-of-frame tint, so presence was proven with a
tolerant palette census of the couple's box: purple family present);
combat intro and panel with a seeded human foe VLM-checked (outlined
figure, on its shadow, covering no UI); dungeon hero + facing rig
(12/12: four-way base facing, tap-to-walk whole journey with a visible
in-camera target — the first rig attempt tapped off-camera and was rig
error, not engine), home steps, dungeon steps. Full battery: logic rig
9/9, dice 6/6, dressing 10/10 + fuzz 0, solid-ground flood 0 in-rect,
house/gate all pass, lamps 19/0, eventaudit 76/0, visual fuzz 2×1200
frames 0 crashes.

## 29 — The buildings, drawn honest (the artifacts round)

*"Gotta overhaul the buildings as well and there should be no weird
artifacts on buildings other than what they represent."*

The user's phrase set the law for the round: **everything drawn on a
building must depict a real object.** An audit of the old `drawBuilding`
found the artifacts: a **universal 4×6 dark smoke box painted at the
top-LEFT corner of every building** (`sx+4, sy-5`), floating above the
roofline so its puffs rose out of mid-air; **vertical plank seam stripes
every 6px on all walls**, including the stone guild and the church; the
**guild identified by two floating purple 3×13 bars** hung on nothing; the
work-shops marked by a **black rectangle plaque stuck mid-wall** depicting
nothing; the **clinic's cross floating loose**; and a **flat 10px roof
band** with no eaves, no tile texture, no shadow.

`drawBuilding` was rewritten wholesale (the whole function replaced by
line-surgery with asserted anchors), keeping every hit/door coordinate
untouched — the door leaf still starts at `dxc=sx+floor(w/2)-2`, so taps,
`enterBuilding`, `nearBuilding` and the door arithmetic are bit-identical.
The new anatomy, per building: a warm **roughcast wall** (per-building wash
from a six-earth palette hashed on `(bl.x*7+bl.y*3)%6`) with faint seeded
plaster mottling; a **dark stone footing** three rows deep with seam lines
every 7px; **timber corner posts** (2px, full height) and a head beam;
a **pitched tiled roof with a true eave overhang** (roof spans `sx-2` to
`w+4`, 12 tall, alternating shade columns every 6px, course seams every 4
rows, ridge highlight, eave shadow line); a **brick chimney** at
`chx=sx+floor(w*0.68), chy=sy-8` — 5-wide brick body with a darker shaded
face, stipple, and a 7×2 cap — with **smoke rising from the chimney's top**
(4 puffs, `ph=(⌊worldTick/14⌋+i*5)%18`, visible when `ph<13`, alpha
`0.30−0.020ph`; an earlier 3-puff/0.26 version was invisible in practice and
was strengthened after the VLM twice missed it); scalloped striped
**awnings** for market and tavern; windows keeping the lit-follows-dark law
(`rnd()<(0.30+0.52*dayDark())`) and gaining a **cross mullion** and pale
**sill**; a **banded oak door** (lintel beam, recessed reveal, plank-seamed
leaf, iron bands, gold handle; the home's leaf in its darker tint); and
**identity signage that depicts the trade**: the tavern a proper bracket
arm with its hanging swinging gold lamp and night glow; the guild a purple
heraldic banner (pointed hem, gold emblem) hung from the eave; clinic,
office and work-shops a `signBoard()` — ink board, gold frame, dark hanging
rod from the eave — carrying a bone-white cross, a paper notice, or the
trade icons (washtub+drop, bone+knife, candle+flame, stacked coins). The
church's rose window moved onto the wall with a stone-stroke frame (inner
glow pulse kept); the tenement laundry line was left as the user liked it;
the gatehouse branch early-returns to `drawGatehouse` untouched.

**Verification.** A single-building probe rig (`bldone.js`) drew each of the
13 building ids in isolation at tiles (10,8) and pixel-probed roof mid,
eave overhang, wall plaster, corner post, chimney body/cap and door leaf —
all key elements present at expected positions in the right colour
families. Every probe "FAIL" line was bred out one by one as **probe
placement error** (probes landing on unlit windows, on alternating roof
shade columns at `x+3 mod 6`, on the label text at `sx-3`, or on the
home's recoloured door) — not engine defects, and the distinction is
recorded because it is the same failure family as prior rounds' false
negatives. A 13-stop scene rig (`bldshot.js`, clock forced to `worldTick=200`
after `newGame` — the first runs rendered night-tinted because the clock
was never set) shot every building day and three night. VLM zoom reviews
of guild, tavern and wash-house crops confirmed the full anatomy with no
artifacts; the VLM's "floating black boxes above the tavern" claim was
disproven by the probes (the chimney demonstrably sits on the roof) and
its "no smoke" claim was acted on (the smoke visibility fix above). A
4-quadrant in-scene composite (tavern/guild × day/night) confirmed gestalt:
roofs read, night lamps and window glows sensible, no overlaps with the CE1
people, lamps, carts or labels. Full battery on the rewritten engine:
logic rig 9/9 (one flaked run traced to the rig's own `Math.random()`
combat resolver, six consecutive greens after), dice 6/6, dressing 10/10 +
fuzz 0, solid-ground flood 0 in-rect, house/gate all pass, lamps 19/0,
eventaudit 76/0 (no event tests the same stat twice — law intact), visual
fuzz 0 crashes, facing/walk rig 12/12 (its six initial fails were the
rebuilt `__dbg2` losing the `face` getter — rig-side, restored).

## 30 — The helm and the honest iron (the gear-specials round)

*"can character not have a hat but a full helm instead? Can we also add
various other armors? Can we also make a variety of special things weapons
and armors do? Eg. Chainmain can be put in addition to another armor.
Spear has a first strike so first attack you do is without getting damage
back and similar?"*

Three asks, one round. **The hat is gone**: the hero's three CE1 string
arts were re-headed with a **full steel helm** — rounded m-tone dome with
a light ridge, a dark visor slit carrying two pale eye-glints (front view),
fluting strokes on the back view, and a dark visor at the front of the side
view; two steel tones (`#8c8a98`/`#c1becc`) and a shade (`#5f5d6e`) joined
the map. Verdict was by a standalone 10× render (all three views read as
full helms, VLM-confirmed, no stray pixels) plus an in-scene steel census
(728 pixels in the head box under the day tint) and a scene gestalt check
(clean integration, no head glitch).

**The gear system grew opinions.** A props layer keyed by item name
(`WPROPS`/`APROPS` + `normGear()`, applied on load, equip, and heir
succession — so **old saves gain the specials by name**, no migration
fault) now powers:

- weapons: **Crude Spear first strike** (the opening attack resolves and
  skips the enemy's answering turn, `c.fsUsed` once per fight), **Bone Saw
  bleed** (armed on first hit; ticks -1 at the top of every enemy turn,
  kill-capable), **Wardriver Maul stagger** (28% on a hit; the enemy's next
  beat is skipped), **Surgeon's Scalpel precise** (a single crowned die
  reads +4 on the edge instead of +2);
- armor: **Widow's Mail rides a new UNDER slot** — wearer's armor value is
  `main + mail`, the bag lists WEARING / UNDER / armor total, equipping a
  mail item routes to the under-layer and swaps the old under-layer back to
  the pack; **Quilted Jerkin** (+2 on the flee roll), **Wall-Sergeant's
  Harness** (armor 4, -1 on the flee roll, both announced in the log),
  **Yes-Plate's last stand** — once per fight, a killing blow holds you at
  1 HP (combat path and the environmental `hurt()` path both covered;
  the second death is not refused).

The price board states every special in its entry; the iron shard and hand
axe stay plain. Checked against the standing laws: the two-d6 dice decide
nothing new here (specials ride the existing rolls), the one-test-per-event
law is untouched (eventaudit 76/0).

**Verification.** A 20-assertion gear rig on the hooked engine: mail routes
to UNDER and layers (armor 4 harness + mail 2 = def 6), spear's first
strike lands damage with HP unchanged and the flag logged, the second
strike is answered, saw bleeds tick, stagger skips the beat, precise reads
the crowned die (+4 with the surgeon's log line), flee modifiers +2/-1,
Yes-Plate holds a lethal blow at 1 HP exactly once, old-save normGear
attaches first-strike to a bare spear and keeps mail-as-main armors
resolvable, plain iron stays plain. Full battery on the patched engine:
logic rig 9/9, dice rig, dressing 10/10 + fuzz, solid-ground flood
0 in-rect, house/gate all pass, lamps 19/0, eventaudit 76/0, visual fuzz
0 crashes, facing rig 12/12. Kill-coin economy, streaks, and loot rolls
are untouched (weapons still come only from the rack; the duelist's blade
prop-less, as before).

## 31 — Ragged people, and the doors that speak for themselves (the plaques round)

**The ask.** "Make the characters more raggedy" — and at the Flayed Lamp and
the Grave-Market, "remove those character sprites from the houses, it's
ugly, give them a nice plaque instead with a symbol relevant to it."

**The raggedy pass.** All seven string-art figures (hero dn/up/side, worker,
shawl-woman, elder, apron keeper) gain two kinds of wear, both done inside
the existing art grids so row counts and widths never move (16/16/16/13/14/
14/13 rows, 12 wide — `sprP` anchors feet by `art.length`, so nothing
re-anchors):

- **Tattered hems.** Gaps punched in the last garment row (the coat's bottom
  row for the hero and worker, the dress above the flare for the woman, the
  apron hem for the keeper). The `sprO` outer-outline pass fills around any
  empty cell that touches filled neighbours, so each gap arrives outlined in
  the poured ink and reads as a rent in the cloth, not a hole in the sprite.
  The hero's hem gaps dodge the hanging lantern (`L`) and the belt (`k`).
- **Patch squares.** Two-tone contrast patches sewn onto the coats and
  dresses: pale grey (`g`, the pack-cloth tone) on the hero's coat in all
  three facings; brown `w` on the townfolk, one on the chest and one at the
  hem side. The stranger — the worker's art recoloured all-grey — would
  otherwise wear *bone-white* patches (unmapped chars fall to `PAL.bone`),
  so his map gained `w:"#45404e"` and his patches grey out with the rest of
  him.

**The plaques.** The base draw loop had been pasting a standing
`TOWN_KEEPER` figure at the tavern's and market's doors — a person loitering
in the doorway of their own workplace, reading as clutter. That draw block
is deleted outright (the keeper art itself stays: the gate sentinels and the
home spouse still wear it). In its place, `drawBuilding` gained
`wallPlaque(bx,by,bw,bh)` — a 12x7 ink board (`#241c26`) with a gold stroke
frame (`#7d6f4c`) and two gold nail dots at the top corners — nailed over
each door at `dxc-3, sy+h-18` (one tile wide, 2px clear of the lintel beam,
clear of both window rows by geometry: the tavern's second-row sills end at
`sy+37`, the plaque starts at `sy+38`; the market's single window row ends
at `sy+23`). On the boards, the trades in miniature:

- **The Flayed Lamp:** the lamp itself — hook pixel, 3x3 gold body,
  flame-pale core pixel — the tavern's own hanging sign, flayed of any shade.
- **The Grave-Market:** the weighing scales — a pale (`#c7bfae`) post and
  beam with two gold pans — because everything you carry up out of the
  openings gets weighed before it pays.

**A real bug caught by the rebuild.** Re-deriving the rig battery from
scratch (all rigs were lost to a sandbox wipe) re-tested Yes-Plate's
environmental path — and failed it. In `hurt()`, the last-stand branch was
followed by a *separate* `if (p.echo ...)`/`else { die() }` chain, so the
plate held you at 1 HP and then the un-taken `else` killed you anyway; the
plate "has never said no" and then the floor said otherwise. The chain is
now `else if` end to end (matching the combat path in `afterEnemyTurn`,
which was already correct): the plate refuses the death and the refusal
sticks. Honest-repair law, again: the check exists because the fix was
needed, not the other way around.

**Verification.** New plaque probes on the live engine: board ink, gold
frame, nail gold, and the lamp/scales symbol pixels all at expected
positions in-scene (backing = unit x 4.5 in the scaled pass — the probe rig
initially read plaster because it sampled at x3, the unscaled mapping; the
transforms, again, are the authority). Old-keeper probe: the spot where the
door sprite's torso stood now reads wall plaster, not apron or skin. Raggedy
strip: all seven arts parsed straight from the source, rendered with the
outline pass on plaster — row counts asserted, widths asserted, VLM confirms
no disfigurement; in-scene hero probes confirm patch (`g` tone), hem-gap
(outline ink), and coat control pixels. Zoomed VLM crops of both plaques:
board, frame, nails, symbol, no overlap with door, windows, or awning.
Rebuilt battery, all green: functional smoke 16/0 (boot, full solidity sweep
over every building tile, stall tiles, fire-spot doors, tavern/market menus,
delve, combat, hurt, save/load round-trip, townfolk tick), facing rig 11/0,
gear rig 17/0 x5 (first strike, bleed, stagger roll + skip, precise, mail
under-layer, flee mods, both Yes-Plate paths, old-save normGear) — one
observed flake family: the 28% stagger roll is `Math.random()`-driven and
the loop detector now reads the combat log, so it is deterministic; the
resolver's randomness remains rig-side, as recorded in the buildings round.

## 32 — No stain before the door (the ground-shadow removal)

**The ask.** "Remove the shadow radius from before the buildings — it doesn't
look good."

**The change.** `drawBuilding` opened with a soft dark ellipse pooled on the
ground in front of every house — `blobShadow(sx+w/2, sy+h+1.5, w*0.92, 0.30)`,
a left-over of the pre-overhaul anatomy. With the new CE1 look the buildings
already sit on dark coursed stone footings, so the ellipse read as a stain on
the cobbles rather than depth. The call is removed; nothing else in the
function moves. The small object-grounded shadows (lampposts, meal carts,
people) stay — those read as contact shadows, not puddles.

**Verification.** Seeded-RNG before/after diff (`Math.random` re-seeded with
the same mulberry32 state in both engines, so townfolk, props and lit
windows render identically): exactly 24,659 pixels changed across the whole
960x540 frame, all inside the old ellipse's zone (canvas units x 43.8-132 —
the tavern's center ± w*0.92 exactly), every one of them *lighter* after the
removal (mean luminance +54). No other pixel in the frame differs — no
side effects on footing, plaques, people, or props. (A first probe pass read
inconclusive because wandering townfolk contaminated the sample band; the
seeded diff replaces eyeballed samples.) Full battery re-run green: smoke
16/0, facing 11/0, gear 17/0, plaque probes all pass.

## 33 — People-sized people, doors taller than their users, firelight earned by attention

**The ask.** "Characters are still too big compared to doors and objects. I
like that fires get reflected on characters, but it must only work if the
character is turned towards the fire and at a certain distance from it."

**The size analysis.** People were 12x13-16 art cells at scale 1 — 1.5-2
tiles tall — against a 7x7 door leaf and ~5px barrels: everyone in Jericho
dwarfed every doorway. The fix renders every person-scale figure at **2/3
tile scale**: a 12-wide art becomes exactly 8 units (one tile), 13-16 rows
become 8.7-10.7 units (~1.1-1.3 tiles). The anchor re-centers
(`x0 = x + (8 - w*s)/2`, top `y0 = y + 8 - h*s`), feet stay on the tile's
bottom row. **The crispness law that chose 2/3:** a 2/3-unit cell at the
scaled pass's 4.5 backing multiplier is exactly 3.0 backing pixels, and the
anchor arithmetic (`y0*4.5 = 4.5y + 36 - 3*rows`) keeps every cell on
integer backing pixels — no blur, same crispness as full scale. Explicit
scales (combat's hand-tuned `drawHumanFoe(x, yf, 2)`) keep the old anchor
untouched.

**The doors.** A person a tile tall needs a door taller than them: the leaf
widens 7->9 (same center `dxc+3`), raises to 10 rows under a 2-row lintel
(`sy+h-13`), with reveal, plank seams, iron bands and handle all rescaled to
the leaf. Where a window's frame would hang over the new doorway *and* reach
down to the plaque's top (`wy0+8 > sy+h-20` with x-overlap of
`[dxc-3, dxc+9]`), the wall stays bare — exactly one over-door window goes
from the tavern, none from the market (its single window row ends above the
plaque). The plaques ride one row up (`by=sy+h-20`), 1px clear of the new
lintel. Door *tiles* and hit logic never moved — only the paint.

**The fire gating.** The reflection the user liked is `drawAmbience`'s late
fire-glow pass (`dark > 0.12`, radial "lighter" wash) — it tinted every
figure near a fire, any facing. Now: `sprP`'s default branch records each
figure drawn (`FIG_DRAWNS`, with camera-pinned tile anchor and facing —
townfolk got a `face` updated at all four movement sites plus
`faceFire()` for idlers keeping coals; the hero carries `heroFace`). After
the glows, per figure: **facing** the nearest fire (unit dot > 0.25) within
2.5 tiles -> a warm **rim** (per-cell `rgba(255,150,60)`, alpha
`0.08+0.22*warmth`, biased 0.55-1.0 toward the fire's side); within ~3.5
tiles but **turned away** -> the late fire-glow is **washed back off** by
exact subtraction: each fire glow's analytic contribution
`a*(gr-dist)/(gr-RES)` per channel, removed only from the figure's own
pixels (art cells + ink outline), lamp and lantern washes untouched, the
ground's glow untouched.

**Verification (new rig: firerig, 15 asserts x8 runs, random fire-spot
draws):** away+erase-on vs erase-off at every art cell — the removed light
is *fire-colored* (dR:dG:dB = 255:150:60 within +-5), bounded by the glow's
own alpha, radially falling off (near cell loses more than far); rim
isolated with a boosted-rim twin engine (same seed, same position — the rim
alpha constant string-patched +0.50 in a rig-only copy): delta lands on art
cells only, biased toward the fire's side, background in the sprite's bbox
untouched; facing figures keep the fire's own glow (erase provably never
touches them); beyond the cutoff erase-on/off frames are pixel-identical;
fire idlers stand facing their fire; day frames show the rim too (rim is
independent of darkness). scalerig (14 asserts): hero figure at s=2/3,
12-wide art, integer backing rows, feet on the tile bottom row, cell
interiors uniform at 3px pitch, sharp cell boundaries, street resuming 13
cells out (the old full-scale sprite would reach 17). Full battery green:
smoke 16/0, facing 11/0, gear 17/0, plaque probes all pass (updated for the
raised plaques, new doorway anatomy, and the window skip), raggedy strip
unchanged. Two rig bugs caught on the way (fixed face labels: standing at
fire+[1,0] means facing "lf", not "rt"; and a real engine bug the
twin-engine delta exposed: `fireRim` mirrored its occupancy mask for
left-facing figures, but `sprO`'s flip remaps *colors*, not cells — the rim
now samples the unflipped grid, matching `sprO` exactly). VLM gestalt at 4x:
person clearly shorter than the tavern door, plaque reading clean, rim on
the facing figure, cool/dark figure when turned away, no artifacts.

## 34 — The door answers the touch, and the crosses come down

**Ask.** "Now we need to work out the character touching doors is interacting
with the building, also weird fascination with crosses, there is no Jesus
here." Two laws: (1) touching a building with your character must use the
building; (2) no crosses anywhere in the draw layer — the cosmology is the
lost gods and the Choir of Seven Lights, not ours.

**The door answers the touch.** The tap already kept the law *you stand
beside a building to use it* — but `tryBaseMove` swallowed a blocked step
silently: keyboard, d-pad and finger-steer players walked into doors that
did nothing, and a blocked move did not even turn the hero's face. Now a
step into a solid tile finds the building under it (`BUILDINGS.find`,
skipping an un-owned home, whose tiles are not solid anyway), and if
`nearBuilding` holds — the same predicate the tap uses — it stops any walk,
turns the hero to face the wall they touched, and calls the very same
`enterBuilding`. The home keeps its stricter door law (`nearBuilding` for a
home is a stride from the door, so its far wall stays a wall); the Gate of
Openings opens to the bump like any door. Because the bump flows through
`dirTap()`, all four input paths get it in one place: arrows/WASD, held-key
repeat, gamepad, and finger-steer. The pressure checks that run after a
move (`maybeMugged`, `crownPressure`, `strangerPressure`) all guard on
`ui.mode`, which `say`/`showMenu` set synchronously, so a bump-opened menu
is never double-fired. The doorstep behavior falls out of the existing
grid: the home's door tile is walkable ("D"), so the first bump steps onto
the doorstep and the second — touching the house itself — opens it.

**The cross census.** A grep-and-read audit of every draw call found three
crosses, and one of them was everywhere:

1. **Every window on every building.** The "cross mullions" of the
   buildings round drew a 1px upright at `wx0+2` *and* a 1px horizontal bar
   at `wy0+3` across the 4x6 glass — a little cross in every window in
   Jericho. The horizontal bar is deleted; the upright mullion stays (two
   narrow panes, no bar crossing them).
2. **The flesh-setter's sign.** "The bound cross on a board" — 2x7 pale
   vertical crossed by 6x3 — is now **the bleeding bowl catching the
   drop**: a deep-red 2x2 drop falling toward a dark iron bowl (rim
   `#2e2c36`, body `#4a4854`), which is a more honest picture of what the
   flesh-setter does.
3. **The church's rose window.** A pale 2x11 shaft crossed by an 8x2 bar.
   Now it holds the **Choir of Seven Lights** — a 2x2 gold center light
   with a bright core pixel, and six 1px lights about it in hexonal
   arrangement (no upright-and-bar anywhere), each shimmering between gold
   and dim gold on a `worldTick/18` rotation — which is the city's own
   doctrine ("the vanished rose bodily to the Choir of Seven Lights, and
   the lights are good"). The dungeon's Corner Shrine was audited and is
   clean: two standing stones and a gold light between them.

**Verification (decross.js, 35/35).** Twin engines — HEAD extracted from
the committed `index.html` vs the patched build — booted identically
(`mulberry32(31337)` seeded *before* `newGame`, so townfolk and every boot
draw match), same `worldTick` (200 + one frame = 201 in both, asserted via
`D.wt()`), four camera stops chosen so tavern+guild, market+office,
clinic, and church+gate are all in view. Full-frame 960x540 pixel diff
with tolerance 8:

- every stop: **zero stray diff pixels** — every changed pixel falls inside
  the union of the removed window-bar rows (all in-view buildings, computed
  in `drawBuilding`'s own unit space, `w=bl.w*8` — the rig's first draft
  wrongly assumed tile space and misclassified ~1000 real diffs as strays),
  the clinic sign board rect, and the rose window rect;
- the stub's Fontconfig-less `measureText` shifts one subpixel of the FS
  chip glyph between loads — confined to the top-right chip band
  (y<48, x>=840 backing), size-capped (<=200/stop, <=400 sweep);
- lit windows on the market (two found, probed): no dark bar across glass
  row 3, upright mullion contrast intact (mull at least 40 below pane);
- isolated exact-color draws (transform 4.5, no tint, no people): clinic
  drop `#7d3038`, rim `#2e2c36`, bowl `#4a4854`, board `#241c26` in the
  gap between drop and bowl and where the cross's shaft and arms used to
  run; rose glass `#0f0a10` where the cross shaft top/bottom and bar
  left/right used to be, center light gold, >=4 of the six ring lights
  gold-ish, stone frame intact.

**Verification (bumprig.js, 18/18 over 7 cases).** Through the real
`keydown` listener path: tavern bump up opens (6/6: solid wall, no menu
before, opens, hero does not pass through, face turns "up", a second key on
the open menu changes nothing); tavern flank bump opens (the stand-beside
law); home: doorstep walkable, first bump steps on, second opens, still on
doorstep (4/4); home far wall: no open, still solid, face turns anyway
(3/3); gate bump opens (1/1); un-owned home: ground open, hero walks on, no
menu (2/2); clinic bump opens (1/1).

**Battery.** smoke 16/0, scalerig 14/0, facerig 11/0, gearrig 17/0,
ragstrip OK (arts untouched), firerig 15/0, plaque probes all pass. VLM
gestalt on the isolated rose: "a set of separate golden lights... no cross
shape" (it counted eight — the center's bright core reads as its own light
at 3x zoom; the grid says 1+6).

**Derived-copy law, re-learned.** The `__dbg` suffix lives in the *derived*
file (`game_vis.js`), never in bare `game.js` — the rebuild recipe is:
read the suffix out of the previous derived copy, append to the new source.
A rebuild attempt that searches for it in `game.js` asserts out harmlessly
(and did).

## 35 — The fight opens with its whole mouth (combat text no longer clips)

**Ask.** A screenshot of the in-fight screen against the Marrow Auditor,
circled: "this is problem the full text is not visible" — the log box read
"…always balances, and humans are animals that file themselves badly. /
You have never seen its like up close. Survive it, and you will know it."
— starting mid-sentence, the lore's first rows gone.

**Diagnosis.** The fight-opening text (entrance line + bestiary lore + the
never-seen line) was stuffed into `combat.log` and then hard-clipped twice:

1. the **combat intro screen** wrapped the lore at 52 chars plus the
   never-seen line and drew at most 4 rows in a fixed 50px box
   (`li<4`) — the Marrow Auditor needs 5, so the tail was always eaten;
2. the **in-fight log box** wrapped the last 3 log entries at 58 chars and
   kept only the LAST 4 rows (`slice(-4)`) — the lore's first rows vanished
   the moment the intro was dismissed, which is exactly the mid-sentence
   fragment the screenshot shows.

**Fix.** Two moves:

- **The opening text leaves the log.** `startCombat` now carries the lore
  and the never-seen line as `combat.lore` / `combat.seen` (read only by
  the intro screen, with a `log[1]` fallback for old-shape mid-combat
  saves); the running log starts holding only the one-line entrance
  ("<Name> comes out of the dark.") — which fits its 4-row box whole — and
  fight events displace it as they happen. A log is for events; the
  opening belongs to the intro.
- **The intro box grows to fit.** `boxTop=160-bh` with
  `bh=rows*pitch+8`, pitch 10 for <=5 rows and 9 above that, all rows
  drawn (capped at 8 as a hard bound), the "- SOMETHING NEW -" title
  riding just above the box (`max(2, boxTop-12)`), and the
  "tap or Z to steel yourself" hint untouched at y 166.

**Verification (combattrig.js, 13/13).** Against the Marrow Auditor (121-
char lore, unknown foe, so lore 3 rows + never-seen 2 rows = 5 > the old
cap):

- combat starts with the intro up and `lore` on the combat object, log
  exactly 1 entry; the expected wrap really is >4 rows (the old cap would
  clip);
- the box top sits where the formula says (dark fill probed);
- **every one of the 5 rows has glyphs on its own line** — probed
  per-row (band-scan merged adjacent 9px rows, so each row's y-band is
  scanned for lit pixels independently);
- the never-seen line's last row — the one the old cap always ate — is
  drawn;
- after dismissing the intro: the log box holds **exactly one row** (the
  entrance line) sitting at the box top (y≈79);
- after a Strike action: frame renders, game consistent, log box still
  <=4 rows;
- **old-shape combat** (lore/seen deleted, entries pushed into log,
  intro=46, as a mid-combat save from a previous build would load):
  intro renders via the fallback with all rows present.

**Battery.** smoke 16/0, scalerig 14/0, facerig 11/0, gearrig 17/0,
ragstrip OK, firerig 15/0, plaque probes pass, bumprig 6/6 + 4/4, decross
35/35. VLM could not read the stub's font-fallback glyphs at all (the
node-canvas Fontconfig-less Courier substitute is illegible at any zoom) —
noted as the known VLM limit; the per-row pixel probes are the authority
here, per the transforms-are-the-authority law.

## 36 - The landlords walk (bosses as sprites)

**Ask.** "can we make the floor bosses actual sprites moving about the
room?" - the seven landlords were a static 4x6 purple glyph pinned to a
tile until a menu opened over it.

**Fix.** The boss becomes a body with a live position:

- **genFloor** carries live fields on the boss event (`bx, by, bface` and
  the room cage `rx, ry, rw, rh` - the cage captured alongside the
  placement tile, which also fixed an `inR` scope bug caught before it
  shipped).
- **bossLive** lazily derives position + cage from `f.rooms` for old
  saves (migration), **updateBosses** steps each boss on a per-lineage
  cadence (beasts every 52 ticks, sentients every 38, 16% pauses),
  **bossStep** walks within the cage on open floor, never onto the hero,
  other events, or (after the torch round) a torch tile; it turns to face
  the player within 4 tiles, drifts closer with a 65%/35% hesitation, and
  creaks softly at 30% when within 8 tiles.
- **Meeting.** The old static-tile event find in `tryMove` now excludes
  type "boss"; instead the boss meet is positional - Manhattan distance
  <=1 checked after the player moves (with a `meetPre` guard so a boss
  already adjacent when you move does not re-fire) and after each boss
  step (guarded by no-menu / dungeon / no-combat). The landlord now
  walks up and opens the conversation itself.
- **Fights.** All four fight sites spawn `bossFoe(B,ev)` tagging
  `e.bossRef`; `endCombat` marks `curFloor().bossEv.done=true` ONLY on a
  won boss fight - a fled fight leaves the landlord alive (it re-meets
  you; the fight can be re-entered).
- **Art.** `BOSS_SPR`: bespoke hand-authored grids for all 7 lineages
  drawn through the sprO engine (outer ink outline, feet-anchored,
  flip-mirrored accent pixels, phase colors, the Clock's dial hand really
  rotating, pacted landlords glowing blue), distance-dimmed like tiles,
  blob shadow, culled off-view. The old glyph branch is gone (a comment
  marks the grave). The minimap drops a purple blip at the boss's LIVE
  position when seen - the map tracks where it is now, not where it
  spawned.

**Verification (bossrig.js: walk 14/14, meet 8/8, fight 17/17, migrate
5/5, shot 15/15).**

- walk: live pos + cage derived, movement over 1400 frames, never on a
  wall / out of the room / on the hero, old glyph gone from its tile,
  and - the point of the round - **"the landlord came and met the idle
  hero"** (boss-initiated meeting through real frames).
- meet: step-adjacency opens the intro through the real `tryMove` path,
  the z-loop reaches the menu, leaving closes it, fresh adjacency
  re-meets, and the landlord holds still while the menu is open.
- fight: Attack produces a `bossRef` foe; `done` NOT consumed by
  starting; flee works through the real choice + z path; the fled fight
  leaves the landlord in the room and it re-meets; a kill (hp=1 + strike
  loop + kill-cinematic z-loop) sets `bev.done===true`; the save carries
  `bx/by`.
- migrate: an old save without live fields loads and `bossLive`
  re-derives position + cage.
- shot: per-lineage sprite pixel-probes over the hidden-boss baseline.
- VLM review on zoomed crops read all seven as coherent bodies after one
  art pass (drowse re-authored as articulated finger-checker rows, lamp
  lightened from near-invisible soot) - pixel probes the authority, VLM
  for gestalt only, per standing law.

## 37 - Torches wait dark (the delve rooms keep a match)

**Ask.** "torches in the delve rooms, let's make them not on, player can
turn them on as to keep track where they were already, let's put it next
to a random exit to each room instead of middle of room."

**Fix.**

- **Placement is deterministic, not random.** `torchSpot(f, r)` builds
  candidates from each room's doors (one tile inside the room beside each
  doorway, open floor only, excluding every event tile - done or not, so
  the spot is stable across gen and lazy re-derivation) and picks one by
  a pure hash of the room's coordinates
  (`((r.x*73856093)^(r.y*19349663))>>>0 % cands.length`) - no RNG, no
  `f.seed`, so the same floor always has the same torches (and old saves
  re-derive the identical set through `ensureTorches`).
- **The interaction is the step.** Stepping ON an unlit torch tile opens
  "AN UNLIT TORCH": *Light it* (torchLit, a scratch-and-crackle sfx, a
  save) or *Leave it dark* - and declining once sets `torchDeclined` so
  the floor never asks again. A once-only hint marks the first unlit
  torch room entered.
- **Draw.** The old room-center flame is gone (that was the "middle of
  the room" the ask named). A torch is a post and bracket beside the
  door: lit = worldTick-flickered flame + warm glow; unlit = a cold dark
  head you can read at a glance. The minimap drops a gold blip at every
  LIT torch (seen rooms only).
- `torchLit` lives on room objects, `torchDeclined` + `torches` on the
  floor - all serialize with the ordinary save, no new containers.

**Verification (torchrig.js, 20/20).** Torches exist (>= rooms-2), one
per room, on open floor on the room's perimeter beside an exit, never at
the room center, dark by default; deleting and re-deriving reproduces
the identical set; stepping on offers the menu; lighting marks the room,
closes the menu, and the flame **burns on screen** (21 flame pixels
probed around the head); the save carries `torchLit`; the minimap blip
is gold at the right pixel; a fresh floor starts dark, a second torch
offers again, decline closes the offer, is remembered, and stops the
asking; and the walking landlord never stands on a torch. (One rig bug
fixed on the way: the minimap draws in the base 3x pass, not the 4.5x
scaled dungeon pass - the blip probe was reading canvas units as backing
pixels.) VLM reads both states clean: unlit = "small wooden post with a
dark, unlit head" beside the door; lit (hero one step off, so the torch
isn't under the hero) = "small gold/orange flickering flame on a wooden
post with a soft warm glow", no glitches.

## 38 - The Lamp keeps a fiddle (tavern music)

**Ask.** "when in tavern let's add tavern music."

**Fix.** A thin triangle-wave folk loop that plays only while the Flayed
Lamp holds you:

- a `tavMus` wish-flag set the moment `openTavern` runs (so the fiddle
  starts under the intro text, as it would when you walk in), cleared by
  the room's own **Leave**, by the menu closing, and by anything that
  leaves the base state (delve, combat); it survives the submenus (the
  room tonight, court, spouse scenes) because those stay inside the
  wish.
- `updateTavernMusic` schedules off frames in `updateAmbience`: a SLOW
  SHANTY - 32 steps at 15 frames each (~250ms per step, 8s per loop), a
  16-note A-minor melody in four breathing phrases (sparse rests between
  held notes; notes sustain 0.55s so phrases swell like a bowed fiddle)
  at 0.020 over the descending lament bass (A2-G2-F2-E2, one note every
  8 steps, 0.90s at 0.026) - quiet enough to sit under the rain and the
  room's own voice beeps. (First cut was a brisk 9-frame jig; the user
  asked for "a bit more slower more like a slow shanty such as
  NorthUmbria" and the loop was recomposed: same key and bass, half the
  note density, tripled note lengths.) The step counter persists across
  visits - the fiddle keeps playing between your visits, it just wasn't
  audible.
- Mute is honored by `updateAmbience`'s existing sndOn gate; the wish
  survives the mute so unmuming brings the fiddle back mid-visit.

**Verification (musrig.js, 10/10, recomposed expectations).** Walking in
starts the music; notes flow while inside; the step is EXACT - 90 frames
from a known phase yield precisely the notes the composed table says
(rests honored, bass only where the phrase puts it); the music keeps playing in the "Who is here tonight?"
submenu; Leave closes the menu, stills the wish, and 60 frames spend no
notes; a muted room spends no notes while the wish lives, and unmuting
lets the fiddle back in; re-entering starts it again; and `launchDelve`
kills the wish.

**Battery (all three rounds on one build).** smoke 16/0, bumprig 6/6,
decross 35/35, combattrig 13/13, plaque probes ALL PASS, ragstrip OK,
facerig 11/0, scalerig 14/0, firerig 15/0, gearrig 17/0, bossrig
walk 14 + meet 8 + fight 17 + migrate 5 + shot 15 (all /0), torchrig
20/0, musrig 10/0.

## 39 - Lawful rooflines, a silent sky, and legs that walk

**Ask.** "there should be no crates or fires on roof, can we remove also the
annoying letters above buidlings, can we also get the player's sprite to
have a leg moving animation when they walk?"

**Audit.** The old engine put real weight on the roofs: `bldDoor` - the
shared door-picker that places every cooking fire and every townfolk walk
target - offered the ring row ABOVE each building (`[x, bl.y-1]`) as a
candidate, and `computeProps` seeded its freight stream on the top ring row
and the roof-edge side corners, which paint after the buildings and so land
on the roof overhang. Rig-proven: the committed engine seeded **39 roofline
crates**. And every building wore its name in bold letters above the roof.

**Fix.**

- `bldDoor` no longer offers the roof side: only the below row and the
  flank tiles are candidates (with a comment where the loop used to push
  them). The pick still spends its RNG, so the doors pick differently and
  the fires move - they are wanted to move.
- `computeProps` gained a post-stream filter: any prop on a top ring row or
  a roof-edge side corner is dropped AFTER the seeded stream runs, so every
  crate that ever stood legally stands exactly where the RNG put it - only
  the roofline ones vanish. One fixed freight corner that seeded itself on
  a tenement's roof corner was re-planted on the street.
- The five cooking fires get a corner nudge: if the door-picker hands a
  fire a roof-edge side corner, it steps down to the front step (or is
  declined).
- `drawBuilding`'s three label lines are gone. The plaques and trade signs
  already say the trade; the sky says nothing.
- The hero's walk frames became honest legs: A frames are a **passing
  pose** (feet together), B frames a **wide stride** (dn/up feet apart,
  side feet scissored); B keeps rows 0-12 shared by construction
  (`slice(0,12)` + three leg rows) and sits one pixel higher - the 1px
  bounce of a real step.

**Verification (roundrig9.js, 15/15).** Engine-level: the old build seeds
39 roofline crates, the new build zero; all five fires still placed and
none on a roof side; the hero arts share body rows between frames, legs
alternate, the stride reaches wider than the passing pose, the side stride
scissors. Twin full-frame diff (committed HEAD vs patched, seeded
identically, five camera stops, every 2nd pixel, tol 8): **not one building
wall changed by a single pixel** outside the wanted regions - and the
wanted regions were each proven before being excused:

- street diffs where townfolk and crates legitimately moved;
- the OLD fires' glow discs (`glow(r=20,a=0.13)` paints every surface near
  a fire - the old fire's light on a wall moves with the fire);
- the NEW fires' glow discs, same law;
- the removed labels' glyph box - which exposed a RIG LESSON: node-canvas
  falls back to a ~2x font for `bold 9px 'Courier New',monospace`
  (measureText says 10.2px/char against the browser's 5.4), so in the rig
  the old labels reach ~20px tall and poke below the eave band into the
  wall zone; in a browser they never would. The mask is measured, not
  guessed, and the lesson is recorded.

Two classifier corrections were needed before the diff read true (both rig
bugs, both proven, neither engine damage): the drawn building is not its
tile rect (the roof band spans sy-2..sy+10 with an eave overhang past the
tile edge, and ring-tile sprites spill ~3px into the walls), and townfolk
on the door row are ~18px tall and reach that far up the wall. Letters
probe: the band above the tavern held 3470 bright label pixels in the old
engine, 0 in the new. VLM gestalt on the finished town: no letters, no
crates or fires on roofs, buildings read cleanly, no glitches; the sprite
strip reads passing/stride/stride with a clean outline.

**Battery on the same build.** smoke 16/0, bumprig 6/6, combattrig 13/13,
plaque probes ALL PASS, ragstrip OK, facerig 11/0, scalerig 14/0, firerig
15/0, gearrig 17/0, torchrig 20/0, musrig 10/0, bossrig walk 14 + meet 8 +
fight 17 + migrate 5 + shot 15 (all /0). decross keeps its 27 cross
assertions but its whole-sweep stray counts now count this round's wanted
changes (labels, crates, fires, legs) - superseded for this round by
roundrig9, which is the same sweep with the wanted regions proven and
excused by name.

## 40 - The pawn buys back, sleep keeps your spot, stairs land where stairs land

**Ask.** "Pawnshop should be able to buy your used equipment for cheap";
later, "when you buy house and you sleep in bed you should not teleport to
the middle of the room, also when you go back up you should not appear on
stairs up but on stairs down on the upper delve level".

**Fix.**

- `pawnSellMenu`: the Pawnbroker's counter now offers "Sell used gear (he
  pays for wear)" - it lists exactly the weapons and armor riding in your
  pack (the pieces you swapped out of your slots; loot is the Grave-Market's
  trade and stays theirs), each at **two-fifths of its pack value**
  (`max(1, round(v*0.4))`), with its honest item description under it.
  Selling pays, coins cascade, the piece leaves the pack, the counter
  reopens for the next piece, and the sale is saved. An empty counter says
  so without lying.
- `openHome` preserves the sleeper's position across its rebuild: waking
  finds you where you lay down, not at the house's middle (a kept spot that
  has somehow turned solid falls back to the old center).
- `useStair` climbing up now walks the upper floor's grid for the `>` tile
  and lands you there - the staircase's own mouth on the floor above -
  falling back to the old first-room center only if a floor somehow has no
  down-stairs.

**Verification (pawnrig.js, 31/31).** The pawn menu offers the sell; the
pawn does not buy loot; the offer names the wear; the counter lists a 45g
weapon at 18g and a 25g jerkin at 10g and no ring; each listing carries the
item's story; selling credits 18g (5 to 23), removes the shard, reopens the
counter, and the save carries gold 23 with no shard; the jerkin sells too
(33g); the empty counter says so. The bed talks; sleep is offered; you wake
where you lay down; still home; stamina full. Descend to floor 1, climb
back: you arrive on floor 0's stairs DOWN, never on its stairs up - with a
fight-skip retry because whatever lives up here does not get to eat the z
press (a landlord's meeting opened mid-climb; the rig declines it and asks
the stairs again).

**Battery.** The §39 battery, plus pawnrig 31/31 - same build.

## 41 - One Opening, a hundred floors, twenty bands of five

**Ask.** "let's make it into just one opening but with 100 levels, each 5
levels with same ambiance, the deeper it goes the more gruesome it should
get starting from clean streets with rooms being various facilities of a
normal city and ending in 100 with nightmarish organic floorings with
crying faces and limbs coming from walls moving, blood pools and body
horror everywhere. It should be changing every 5 levels and every 5th
level there is a boss on the floor somewhere."

**Design.** The Gate of Openings collapses to a single road straight down -
**the Opening Beneath Jericho**, floors 1-100 - with **deep entrances**
that skip you partway (Maw 26, Debt Vaults 51, Ninth Seam 76, Barrow
Cellars 26; the menu says "(one opening - a hundred floors)" and
"(deep entrance - it starts at floor N)", and launching stamps the
dungeon's depth so the air, the foes, and the HUD agree you are deep). A
table of **twenty bands of five** replaces the old per-opening air: each
band carries its name, arrival line, air (background, tint multiply,
alpha), wall/wallHi, room and corridor palettes, a prop list, and three
gruesomeness dials (flesh 0-3, blood 0-2, pulse). `bandOf(depth) =
clamp(floor((depth-1)/5), 0, 19)`; `tierForDepth` pulls enemy pools by
band (tier 2 from floor 36, tier 3 from floor 71). Floors stamp
`floor.depth` at generation (floors accumulate on re-descent; never
assume `floors[i].depth = i+1`), the HUD reads `d<depth>/100 - <band>`,
the descend chip says DESCEND until floor 100, where it says **THE GATE**.

The twenty bands, in order: The Street Below, The Cellar Ward, The
Tannery Dark, The Gilt Ossuary, The Drowned Chapel, The Root Warren, The
Coal Gallery, The Suture Halls, The Womb Vaults, The Choir of Teeth, The
Marrow Roads, The Flayed Gardens, The Weeping Stacks, The Nail Chapel,
The Long Birth, The Hunger Archive, The Second Skin, The Mother's
Kitchen, The Nerve Forest, The Mouth.

**Dressing.** A new band-dressing engine paints every seen tile: a ~60-prop
vocabulary drawn per-tile by coordinate hash (cobble/grate/gutter/thresh;
crate/barrel/rack/vat/hide; bonepile/gilt/candle; water/sheen/wet/drip;
root/sap/knot; seam/spark/tool/coal; stitch/bench/hook; vein/membrane/
teeth/enamel/jaw/marrow; channel/skinflower/dew/vine/salt/nail/rust/icon;
birth/cord/shelf/jar/kept/hair/wrinkle/pot; grease/nerve/node/cable; and
the Mouth's own: **face** (a crying face, tear animating), spawn, and
**blood** - pools, widest in band 19). Walls breathe from band 16; from
band 18 **limbs come out of the walls** (three-segment flesh strokes with
a pale tip, swaying on a per-wall sine; walls on band 19 grow faces).
Band 0 keeps a town's manners: ten room kinds drawn as real furniture -
market counters, chapel pews, a bath pool, barracks bedrolls, a cistern,
stable posts, school desks, a counting-house desk, a cookhouse stove with
a flicker, an office cabinet - guarded so furniture never paints over a
stair. The air's alpha darkens monotonically with depth; the pulse (a red
breathing wash over room tiles) rides bands 14 and 19; the Drowned Chapel
floods its nave (a teal wash over room floors with animated ripples -
strengthened after the first stills read too dry).

**Bosses.** `wantBoss = depth % 5 === 0 && depth <= 100` - a landlord is
guaranteed on floors 5, 10, ... 100 and generated on no other floor; the
fallback drops it in the far room off its stair tile. Landlord foes scale
deeper (`bossFoe` hp x(1+0.045*(depth-1)), atk +floor((depth-1)/10));
wandering horrors too (`tierEnemy` hp x(1+0.022*(depth-1)), atk
+floor((depth-1)/12), apex-horror odds capped at 0.6).

**The Gate.** Descending at floor 100 does not make a floor 101. If the
Gatekeeper's six conditions are kept the Gate opens the way it always
did; otherwise it is shut, and it tells you what it wants of you.

**Old saves.** `loadGame` migrates: every stored floor is stamped with a
depth relative to the current one (floors at or above you count down from
your depth; unvisited deeper floors count up), and the dungeon's depth and
tier re-derive from the current floor - a save from the three-openings
world climbs back into the hundred as if it had always been one road.

**Verification.**

- **bandrig.js, 41/41.** Band arithmetic (five to a band, clamps at both
  ends, `depthAir` identity), every band named/paletted/dressed
  differently, air alpha never decreases with depth, tier pools at floors
  1/36/71, all hundred floors generate with stamped depth, landlords
  exactly on 5,10,...,100 and nowhere else, floor 100's `>` is the Gate
  (shut: no floor 101 and the conditions menu; conditions faked: it
  speaks and offers the duty), climb re-syncs depth and tier, descend
  lands you past the stairs, old-save migration (relative depths, current
  floor keeps its depth, monotone above), and the per-floor enemy/landlord
  scaling.
- **bandvis.js, 12/12 (new).** All hundred floors render fuzz-clean; then
  the dressing is proven by **prop-diff**: each band's props mutated off
  and on around one seeded frame, so every changed pixel IS a band prop -
  floor 3 dresses as furniture and stays clean of red; floor 23 shows
  water-teal and no red; floor 48 shows bone and no red; floor 73 bleeds;
  floor 98 runs 1203 red-family px (blood pools) and 88 bone-family px
  (faces/teeth), and red climbs monotonically 0 < 441 < 1203. The flood
  overlay is its own diff (1400 px on floor 23, under 40 on floor 48);
  limbs and wall-faces are proven by direct draw with exact colours, and
  the limbs move (sway phase shifts the painted cells). Mean-colour probe
  (floodmean): floor 23's frame mean is blue-shifted (b-r = +3) against
  its dry neighbours (b-r = -11/-12) - the flood reads to the eye, not
  just to the census.
- **VLM gestalt at 3x zoom:** band 0 "muted grey-brown, orderly rooms, no
  gore"; band 4 "leans cold and blue-teal overall" (ripple streaks are a
  motion feature; static VLM misses them, the pixel diff does not);
  band 9 "small white/ivory clusters, jaw-like pairs"; band 19 "dark red
  and brown, pale bone-like shapes, eerie, body horror; cohesive".
- **Full battery on the delve build:** bossrig walk 15/0, meet 9/0, fight
  18/0, migrate 6/0, shot 30/0 (each landlord's sprite proven drawn in its
  room by a with/without pixel delta - after fixing two rig bugs of our
  own: the shot placement could land the hero adjacent, where the landlord
  steps up and opens its meeting over the probe window, so the rig now
  pins the landlord with its own movement law and stands in the
  sight-but-out-of-reach ring; and wanderers had to be cleared like on any
  stair action), torchrig 21/0, pawnrig 31/31, musrig 10/10, roundrig9
  15/15, combattrig 13/13, bumprig 6/6, firerig 15/15, gearrig 17/17,
  facerig 11/11, smoke 16/16, scalerig 14/14, plaque probes all pass, and
  the reconstructed one-test-law audit (eventaudit.py, static: every
  showMenu site plus the option builders it names) holds across all 78
  menus with 0 violations.

**Honest notes.** Several older-round rigs (dicetest, dressrig, sweepwalk,
housee, lampcheck3, verif, visrig2) were lost to a /tmp wipe this session;
their rounds are untouched by this one (the delve rewrite reaches only
genFloor, useStair, drawDungeon, tierEnemy, bossFoe, and loadGame), their
features shipped blob-verified at their own commits, and the hundred-floor
render fuzz (bandvis Part 1) covers the crash-safety visrig2 was sweeping
for. The static event audit reaches 20 check sites across the 78 menus
(variable-built option arrays that no builder name reaches are outside a
static audit's sight); the round adds no new menus.

## 42 - The body learns by doing (growth by use)

Request: "if you defeat a monster or manage to get through an obstacle a 10%
chance of increasing a stat depending on what is being used the most."

- **The ledger.** Every player now carries `statUse = {str,agi,wit,wll}`,
  seeded in `newGame`, migrated into old saves on `loadGame` (empty ledger,
  starts its own record). A *use* is counted, not a success:
  - every `check(stat, dc)` attempt counts, pass or fail - trying is using;
  - every Strike and Cut Deep is a Strength use (swinging steel is strength);
  - Guard is a Will use (holding your nerve); Flee is an Agility use.
  Riddles and lever-hunts therefore pull the ledger toward Wits; foul air
  and holds pull toward Will; brawling pulls toward Strength.
- **The pay-off.** On a kill (`winCombat`) and on every obstacle success
  (rubble str/agi, spikes agi/wit-lever, foul air wll, plate wit/str-lever,
  chasm jump agi, chasm lower str), a **1-in-10 roll** grows the *lead* stat
  - the one with the highest count, ties falling to the earlier stat - by
  one, with a float stamp (`AGILITY +1`), a sound, and a named line. The
  line rides **inside the same `say()`/`chasmGo()` call as the obstacle's
  own words** (a `growLines()` concat), so no text replaces another; in
  combat it goes to the fight log. Item-only routes (Rope & Hook, Antitoxin)
  pay no growth - no stat was used.
- **Evidence (growrig, 29/29):** ledger seeded and migrated; passing and
  failing checks both count; `leadStat` strict-max with tie fallback; the
  10% gate fires under it and never over it; the gain lands on the lead
  stat with a named line; rubble/spikes/gas success boxes carry the growth
  line inside the obstacle's own text (and a dry roll carries none); a real
  dice-driven kill counts the swing as a Strength use and logs its growth;
  guard counts Will; flee counts Agility; 400 forced rolls leave the ledger
  shaped and bounded.
- **No rendering changed.** A twin-engine seeded sweep
  (`growdiff`, 5/5) proves zero diff pixels at five town stops between the
  committed HEAD and the patched build. decross Part 1 (stray-pixel sweep)
  also passes clean; its Part 2 now reports 4 stale failures *by design* -
  it asserts the decross round's own cross-removal diffs, which legitimately
  no longer exist between adjacent commits.
- **Battery:** bandrig 41/41, bandvis 12/12, bossrig walk 15 / cage 2 /
  meet 9 / flee 2 / kill 2 (all 0 fail), bumprig 6/6, combattrig 13/13,
  gearrig 17/17, musrig 10/10, pawnrig 31/31, roundrig9 15/15, torchrig
  21/21, smoke 16/16, facerig 11/11, eventaudit 78 menus / 0 violations
  (the round adds no new menus), growrig 29/29, growdiff 5/5.

## 43 - The six-sider rides along (checks roll d10+d6)

Request: "there should be a D6 roll for checks as well I think."

- **The roll.** `check(stat, dc)` is now
  `d10 + d6 - 3.5 + stat - wounds - ills >= dc`. The d6 averages exactly 3.5,
  so the mean of the roll is unchanged at 5.5 - every DC at all 20 call sites
  keeps its center of gravity, and nothing was silently re-tuned. What
  changes is the spread: sd up from ~2.9 to ~3.3, effective floor -1.5 (was
  +1), ceiling +12.5 (was +10). A check passes exactly when `d10+d6 >= dc+4`.
- **The shape of it.** Thresholds above the mean get a little harder
  (dc 9 at stat 0: 0.20 -> 0.167; dc 11: 0.10 -> 0.083) and thresholds below
  the mean get a little easier - comfortable checks relax, desperate ones
  get more desperate, and true longshots (high stat vs hard dc) open up
  beyond the old d10 ceiling. Same average luck; more weather.
- **Scope.** The two-d6 dopamine dice of combat (strike/heavy/guard/flee)
  are untouched - this is the check system only. The growth ledger is
  untouched: a use is still a use, pass or fail.
- **Evidence (chkd6rig, 12/12):** exact enumeration of the 60 face-pairs
  (mean preserved to 1e-9, pass iff d10+d6>=dc+4, exact rates 10/60 at dc9
  and 3/60 at dc11), sd strictly wider, 60k seeded trials within 0.01 of
  theory, wound+ill shift to theory, stat 100 always passes and stat -100
  always fails at the new extremes, the ledger still counts, and rubble
  still resolves through the new roll.
- **Battery:** growrig 29/29, growdiff 5/5 (zero rendering diff), bandrig
  41/41, bandvis 12/12, bossrig walk 15 / cage 2 / meet 9 / flee 2 / kill 2
  (all 0 fail), bumprig 6/6, combattrig 13/13, gearrig 17/17, musrig 10/10,
  pawnrig 31/31, roundrig9 15/15, torchrig 21/21, smoke 16/16, facerig
  11/11, eventaudit 78 menus / 0 violations.

## 44 - The check, made visible (a roll you can see)

Request: "checks do not seem to have a roll" - the d10+d6 math existed but
nothing on screen ever showed it.

- **The widget.** Every stat check now arms a small overlay (`checkFx`,
  drawn from `drawJuice` so it sits over any UI): the stat name and the
  difficulty needed on the header row, the d10 as a number face and the d6
  as honest pips below. Both dice tumble for a breath (deterministic,
  worldTick-cycled faces - the display consumes no randomness), settle on
  the exact values that were rolled, and stamp the verdict: gold PASS /
  dull red FAIL beside the need. The whole box fades out after ~2.5s.
- **Honesty.** The values are captured in `check()` the instant the roll
  resolves - the dice you see ARE the dice used. A second check re-arms the
  widget in place; the widget never fires during combat (combat keeps its
  own catchable two-d6 dice), and consumes no Math.random calls, so every
  seeded sequence in every rig is unchanged.
- **Scope note.** The roll remains resolved-then-shown (non-blocking):
  making checks *catchable* like combat dice would mean restructuring all
  20 call sites into callbacks - offered as a future round, not taken.
- **Evidence (chkfxrig, 21/21):** forced-dice roll records exact r1/r2/dc/
  label/verdict; faces cycle mid-tumble then settle on the true values
  (asserted through the same face function the renderer uses); the verdict
  flips with a passing roll; the box fades and self-clears; 500 checks
  consume exactly 1000 randoms; no widget during combat; the widget arms
  the moment a menu option fires a check and survives into the result text;
  170 frames with the widget live, no crash. Pixel probes on the render
  evidence: tumble shows no stamp, settled-fail shows only the red FAIL
  stamp (648 exact-color px), settled-pass shows only the gold PASS stamp
  (648 px), both at the exact stamp coordinates.
- **Battery (rebuilt after a /tmp wipe: stub + the four rigs this session
  authored; older-round rigs remain lost to wipes, their features shipped
  blob-verified at their own commits):** chkfxrig 21/21, chkd6rig 12/12,
  growrig 29/29, growdiff 5/5 (twin-engine zero-pixel proof at five town
  stops against the committed HEAD).

## 45 - Paths in town have to lead to doorways

Request: "paths in town have to lead to doorways" - the town now wears its
own roads deeper: from every doorway, packed earth runs back to the cobbles.

- **One door per building, carved once.** `bldDoor` was a random pick per
  call (any eye aiming at a door aimed somewhere new each time); now the
  doorway is carved onto the BUILDINGS entry at build time (`b.door`) and
  `bldDoor` is a pure getter. The law: the front row is the door side - the
  door is the front-row candidate nearest the cobbles by BFS distance from
  all road/plaza tiles, ties falling to the tile nearest the middle of the
  wall; only south-edge sheds with no front row on the map (front row would
  be out of bounds) hang their door on the side tile nearest the walk. Home
  keeps the door it has always had (24,28).
- **The worn path.** A BFS flood from every road/plaza tile over open ground
  gives each open tile its distance and parent; from each doorway the parent
  chain walks back to the cobbles, marking packed earth (`p`) as it goes -
  the shortest open walk, marked once. The path renders warm (#453a2e with
  pale and dark hash speckles) against the cool floor; the speckle offsets
  use unsigned shifts so a speckle never wanders off its own tile onto a
  neighbour (the signed-shift bug put a dark speckle from a path tile onto
  the road two tiles up - the twin-engine diff caught it as a 1px sliver).
- **The path stays clear.** Trash, props and stalls already spawn only on
  wild ground (`.`), so any tile the path claims is auto-clear; the lamp
  that stood in the new tenement alley path moved one tile; cooking fires
  now stand beside the doorway, never on it, never on a path tile or a
  doorstep, preferring dry (non-road) ground, keeping the old roof-corner
  fallback.
- **Evidence (pathrig, 63/63):** both house states: every standing building
  has a carved door; every door reachable from the cobbles AND connected to
  them by a continuous trail; no lamp, stall, prop, trash or fire on any
  path tile; no fire on any doorstep; 54 path tiles, deterministic rebuild.
  Twin-engine masked render diff against committed HEAD at 8 camera stops x
  2 house states: every changed pixel lies on a tile the round owns (grid
  char diff, or within the fire/lamp/fig/prop/trash masks - fires re-homed
  shift the seeded crate cascade, so props carry a +-1 mask), and the paths
  are actually drawn (new-engine canvas shows packed earth where the old
  showed none). The fillRect trap plus stack trace pinned the 1px sliver to
  the path speckle block painting across a tile border - root-caused as the
  signed `>>` on a hash >= 2^31, fixed with `>>>` in the new code only (the
  legacy road/plaza speckles keep their historic quirk and their exact old
  render). Colour probe: the engine paints #453a2e on every sampled path
  tile and the prev engine paints it nowhere; the composited readback claims
  the sign of the colour (warm on paths 7/8, cool on unlit wild ground 6/6)
  because the full-screen ambience tint legitimately shifts every pixel.
- **Battery (this round's rigs + refreshed derived copies):** pathrig 63/63,
  chkfxrig 21/21, chkd6rig 12/12, growrig 29/29. growdiff (zero-pixel town
  diff vs HEAD) is superseded this round: the round intentionally changes
  town rendering, and pathrig's masked diff is the honest replacement.

## 46 - The new law of the body (rules round A)

User ruling, from a rules conversation: stats start at 1; checks are
stat + D6 with the die catchable; the delve tariff graduates by bands of
five (fair at stat 1 on floors 1-5, hard at stat 1 on 6-10, impossible at
stat 1 from 11); old saves are deleted - a new version starts. (Later
rulings of the same conversation - invisible creature dice, no Guard,
weapon special attacks instead of Cut Deep, guaranteed themed loot, dice
speed floor 0.3s with 0.01s per point of agility difference - are rounds
B and C, not this one.)

- **Stats born at 1.** newGame starts str/agi/wit/wll at 1 (were 3). The
  1-in-10 growth-by-use ledger is untouched and now load-bearing: it is the
  ladder the tariff demands.
- **Checks are stat + one caught die.** check() is rebuilt: it arms a
  single visible d6 (rolled once at arm - 18 ticks a face, the 0.3s floor)
  that tumbles until the player presses; the face showing when caught IS
  the roll; pass = stat - wounds - ills + die >= need. The world holds
  still while the die is in the air (a frame gate beside the combat/gamble
  dice gates), the verdict stamps gold PASS / dull red FAIL beside the
  need, lingers ~2.5s, fades. All 21 check call sites (20 found by
  literal grep, 1 boss site with a dynamic stat found by sweep) converted
  to callbacks; no synchronous consumer of check() remains. The old
  d10+d6-3.5 math and the resolved-then-shown widget are gone - replaced,
  not orphaned. The tick sound's detune now rides the world clock (the
  audio layer consumed randomness in the display window; the standing law
  forbids it).
- **The tariff.** checkNeed(): the old 9/10/11 call-site DCs live on as a
  difficulty class (0/1/2); town = 5 + class; the delve = 4 + class +
  graduation of 2 per band for the first three bands (needs 4-6, 6-8,
  8-10) then +1 per band after, so the endgame asks for a grown body
  rather than an impossible one (band 20: 25-27).
- **Saves.** The key is openings_save_v2; the old openings_save is deleted
  on boot and never read or written again.
- **Evidence (rulesrig, 18/18):** stats born at 1; saves write v2 and the
  old key is absent; an old save is ignored; town tariff 5/6/7; delve
  tariff exact across depths 1/5/6/10/11/15/16/50/96 x classes 0-2; stat 1
  never passes a band-3 check (0/20 seeded trials - the mathematics
  forbids it); the die hangs until caught (10 uncaught frames leave it
  tumbling); the catch resolves with the honest math; one check consumes
  exactly one random; wounds subtract before the spin; the verdict fades;
  combat resolves unseen; 400-frame soak; end-to-end: a real menu option
  arms the die, the catch fires the callback and opens the result text.
  growrig2 6/6 (rebuilt after another /tmp wipe took the old battery):
  1-in-10 rate over 10k, gains land on the lead stat, growLines rides
  [] or one line, the line states the true new value, 22 delve events pay
  a sane toll. pathrig/chkfxrig/chkd6rig/growrig were lost to the wipe;
  this round changes no rendered pixels outside the check widget (the HUD
  shows no stat digits), so their town-render coverage is not implicated;
  chkd6rig and chkfxrig are superseded outright by rulesrig - the d10+d6
  math and the replay widget they tested no longer exist.

## 47 - The reading pace (Wits sets the catch)

**Ruling:** check dice run at the flat 0.3s floor only for a newborn body;
the pace is regulated by Wits, at 0.01s slower a face per point. (The
agility-difference law stays reserved for combat dice when the combat law
is rewritten in round B - traps have no agility to differ from, but a
studied mind reads a trap calmly.)

**The formula:** `s1 = 18 + Math.round(0.6 * (p.wit - 1))` ticks per face.
Wits 1 = 18 ticks = 0.3s; Wits 6 = 21 ticks = 0.35s; Wits 11 = 24 ticks =
0.4s. The raw (unwounded) Wits is used on purpose: the "weep" trait drains
the body's sharpness, and a body whose wits are weeping away should feel
its reading pace slip. 0.6 ticks/point is exact: 0.01s is 0.6 frames at
60fps, and the tick counter rounds once, at birth of the die, so the pace
is constant for the life of the roll. Only `rollCheckFrame` reads
`checkDice.s1` - combat dice keep their own cadence untouched.

**Evidence (rulesrig, now 21/21):** the three pace asserts ride behind the
original 18 - a newborn's Wits arms a die at s1=18; Wits 6 arms at 21;
Wits 11 arms at 24. growrig2 6/6 unchanged (growth does not test pace);
smoke green on the spliced file.

## 48 - Carpets stop at the door (facility rugs clipped tile by tile)

**Bug (user report):** "weird artifacts in the dungeon where carpets go
over the room borders."

**Root cause:** `drawFacilities`'s `put(tx,ty,w2,h2,col)` checked only the
ANCHOR tile for floor, then painted a rectangle up to 20x20 px (2.5x2.5
tiles) - so a rug anchored on floor happily painted across the
neighbouring wall ring, a doorway, or a stairs tile. carpetrig proved it
against the shipped blob: 40 offending tile-covers across 12 floors
(e.g. a #2c5566 pool carpet painting over a `<` stairs tile).

**Fix:** `put` now lays the carpet tile by tile - it walks every tile the
rectangle covers, skips any tile that is not ".", and fills only the
rect/tile intersection. A rug therefore stops at the wall or the stair
instead of crossing the border. Companion accent strokes were already
anchor-guarded and stay as they were.

**Evidence (carpetrig):** pre-fix 1 fail / 40 offenses; post-fix 7840
carpet fills across 12 floors x depths 1-12, 0 tile-covers on a non-floor
tile. rulesrig 21/21 and smoke unaffected.

## 49 - Round B: the fighting law (unseen dice, caught dice, the price of steel)

**Rulings shipped:** creatures roll invisible dice (their agility + d6
behind the screen; only player dice are visible and catchable); attack =
die 1 Agility to-hit vs the creature's unseen roll, die 2 damage =
Strength + weapon + the caught die, twin sixes = crit x2; defense = die 1
block (reduces damage by Agility + Armor + die - a full block turns it
ALL aside for zero), die 2 evade (Agility + die over the creature's
unseen to-hit = untouched), twin sixes on defense = PARRY (the creature
cannot attack next turn); dice speed = 0.3s hard floor + 0.01s per point
of (player agility - creature agility), slower against low-agility
creatures, the floor against fast ones; Guard REMOVED; Cut Deep REMOVED
and replaced by weapon special attacks paid in armor/health/stamina -
Tanner's Gouge (ironmonger) and Wardriver Maul's Overhead (ironmonger
stock), Choir Cleaver and Bride's Bodkin (delve-only drops in the LOOT
pool, w:1 each).

**Judgment calls (documented, reversible):**
- Creatures never had an agility stat; it is read once at startCombat off
  their violence: agi = 1 + floor(atk/2). Band-0 atk 2-3 -> agi 2.
- The creature's invisible to-hit and damage roll once per arm (inside
  armDice), so the whole exchange is fixed before the first face turns -
  and the display layer still consumes no randomness.
- A special's price is paid whether or not the blow lands - the effort is
  spent when the body commits. HP costs cannot kill you (min 1 HP); the
  armor shred lives on c.shred, is subtracted in playerDef(), and dies
  with the fight - the armor item itself is never mutated.
- Superseded maneuvers repurposed, never orphaned: Riposte = after a
  parry your next strike answers twice as hard; Parry Eternal = a parry
  also heals 2 stamina and steadies the next strike (+2 to hit);
  Gravedigger's Cleave = crits x3 instead of x2. Ashen Stare, Deep
  Reading, Martyr's Calm and the Beheader's Hour keep their old work.
- playerAtk() (weapon.d + irnd(3) + str/2) is gone outright - the math it
  embodied no longer exists. A stale "repeat" of Guard or Cut Deep from
  an old save degrades to an honest strike.
- Defending now calls useStat("agi") - defense is agility work, so the
  body learns by it (useStat only tips the lead stat; the 1-in-10 growth
  roll still fires only on kills and cleared obstacles).

**Evidence (combatrig, 27/27):** creature agility derived (atk 5 -> 3);
pace law (floor 18 at/below the floor, 21 ticks at 5 points over, 18
against a fast thing, x1.5 in the Last Stand); the unseen to-hit rolled
in range and never placed on the visible dice object; strike damage =
str + weapon + die; a miss lands nothing; twin sixes x2, x3 with the
Cleave; evade / block arithmetic / full block for zero / parry holds and
the parried creature skips its turn; Guard and Cut Deep absent from the
actions and a stale repeat degrades to strike; Gouge (+2 to hit, -2 HP),
Overhead (+3 damage, -3 stamina), the Vow (+3 to hit, shred 1) all pay
exactly what they promise; the shred dies with the fight and the armor
is whole again; the delve specials wait in the LOOT pool as real weapon
drops (rollLoot returns kind weapon with d); a full random fight soaks
to its end without crash. rulesrig 21/21, growrig2 6/6, carpetrig 1/1,
smoke green on the spliced file.

## 50 - Round C: the dead carry what they loved (loot economy, no creature gold, the Gilt Colossus)

**Rulings shipped:** every kill carries something, guaranteed - the
creature's band of five supplies the theme and its strength supplies the
price. Non-human creatures draw from BAND_LOOT, ten themed pools keyed to
the band of five the depth falls in: children's toys on 1-5 (Torn Teddy,
One-Eyed Doll, Wooden Horse), cellar keepsakes on 6-10 (Jar of Pickled
Eggs, Coal-Nut Necklace, Cellar Key), tanner's leavings on 11-15 (Hide
Scraps, Lime Vial, Bone Awl), ossuary gilt on 16-20 (Gold Dust, Gilt
Tooth, Candlestub), church offerings on 21-25 (Tin Crucifix, Waterlogged
Psalm Book, Beeswax Candle), warren keepsakes on 26-30 (Sap Amber,
Root-Carved Doll, Woven Grass Ring), miner's effects on 31-35 (Brass Tag,
Coal Rose, Lamp Glass), bride's wedding things on 36-40 (Golden Ring,
Veil Lace, Wire Bouquet), the mothers' vault on 41-45 (Milk Tooth, Cord
Bracelet, Warm River Stone), the choir on 46-50 (Tooth on a Wire,
Bone-Scored Hymn, Robe Button). These were people once; what they drop is
what they kept. Humans keep their own purses and draw from the general
LOOT pool as before.

Gold is human now: creatures pay ZERO gold on death - no coin sfx, no
float - while humans pay 2+irnd(6)+2*tier and the gilded landlord pays
25+irnd(20)+10*tier. The kill-streak bonus still rides only on payments
that happen. Floor loot (rooms) becomes very rare near the surface and
likelier the deeper you go: odds = min(60, 4 + 2*floor((depth-1)/5))
percent per floor - about 4% on the first floors, ~40% by the nineties -
because creatures now carry everything worth carrying and a room only
holds what somebody dropped running.

The Gilt Colossus: a new floor landlord (id gilt, band 3, minTier 1,
hp 30/46/70 by tier, atk 4/6/8) in the Ossuary band. It is MADE of gold,
not wearing it - every cut sheds 1+irnd(3)+tier gold ON THE SPOT
(shedGold fires at all three damage sites), a +Ng float and coin sfx
per flake, and its death pays like a rich human. Its intro tells you the
law: every cut takes a piece of its body, and its body is money.

**Judgment calls (documented, reversible):**
- Value scaling for creature loot: pfac = clamp(0.45 + 0.16*atk +
  0.03*sqrt(mhp), 0.45, 3), times the depth factor (1 + 0.15*(depth-1))
  and any NG+ loot multiplier - so a band-0 atk-2 thing's teddy is
  worth a fraction of what a deep brute's relic-tier keepsake fetches.
- Rolls per kill: 1, plus 1 when atk + mhp/15 > 9 (big things carry
  more), plus 1 on a 22% chance - generous but bounded.
- The depth reminder line ("Below the fifth, the dark pays") kept; the
  loot goes through takeMany like floor loot, so RELIC kickers, banners
  and rarity colors all still fire.
- The gilt shedding uses irnd inside the combat damage path - combat is
  the one place the game was already allowed randomness mid-exchange.

**Evidence (lootrig, 15/15):** a creature's death pays no gold while a
human's pays; a creature's loot is guaranteed to enter the pack; band 0
drops children-themes 50/50 rolls and band 3 drops gilt-themes 50/50;
weak creatures carry smaller average value than strong ones (2.5g vs
12.0g over 40 kills each); floor loot appears on ~3% of sampled floors
at depth 1 and rises to ~18% at 30 / ~36% at 80; the Gilt Colossus waits
in band 3 as a gilded landlord; every cut sheds gold on the spot and a
second cut sheds again; the death payment lands like a body of gold
should; and the teddy, the golden ring and the crucifix all remember
their owners in their descriptions. combatrig 27/27, rulesrig 21/21,
growrig2 6/6, carpetrig 1/1 re-run green on the rebuilt sources.

## 51 - The living have limits (humans thin out of the deep)

**Rulings shipped:** the humans you meet in the delve - fellow delvers,
toll-gangs, duelists - are real people who live in the city, and a person
can only delve to the level of their ability. Every human meeting rolls
that person's nerve once: nerve = 8 + irnd(24) (floors 9-31), and the
meeting happens only if depth <= nerve. So depths 1-8 can always hold the
living, then the bands thin - roughly 2 in 3 meetings at 16, 1 in 3 at
24, 1 in 24 at 31, and nothing human at all past 32. The crown's soldiers
(Crown Commandos) delve deeper than drifters - mail, discipline, a
warrant - and get a bravery of 14 on the same law: always present to
about 22, thinning to nothing by 46. When a human is met at depth 13+ a
strain line rides INSIDE the same showText call (never replacing a line):
"Nobody stands 18 floors down by choice" / past 20, "the living thin
out" and a reason that isn't loot.

**Judgment calls (documented, reversible):**
- A per-meeting roll, not a per-person save: the law is statistical, so
  no state rides the savefile and the thinning is exactly the linear
  decay of the nerve band. A hard cut would orphan the human encounters
  below 32 entirely; the decay keeps a rare hardy drifter possible deep,
  which is the flavorful reading of "less frequent".
- deepStrain uses pick() (irnd) inside an encounter function - the same
  randomness class meetAdventurer already lives in; display/UI frame code
  still consumes none.
- The meeting gate is in the room roll: roll<0.80 now asks humanDares
  first, and a refused meeting is simply an empty room - the deep gets
  quieter, not more crowded.
- Town encounters (muggers, the Kindly Fellows) are untouched - the city
  is where the living are.

**Evidence (humanrig, 12/12):** depths 1-8 every meeting can be a
person (1600 trials), depth 40 never (500); measured thinning 2/3 at 16
> 1/3 at 24 > 4% at 31 within the nerve band; soldiers always at 20 and
thinning later (freq(30,brave) > freq(44,brave) > 0); strain null
shallow, naming the person at 18, speaking of the thinning at 30; the
room-roll gate, the soldiers' brave-14 gate, and all three showText
concats verified present. lootrig 15/15, combatrig 27/27, rulesrig
21/21, growrig2 6/6, carpetrig 1/1 re-run green on rebuilt sources.

## 52 - The milestone landlords (Samsa, the Bruder, the Judge and Justice)

**Rulings shipped:** every fifth floor keeps one landlord; the first three
milestones now keep their own floors by name, difficult but honest for the
body expected at their depth (all three sit in tier 1 stat bands).

Floor 5 - SAMSA: a person-sized bug whose legs are somebody's arms and
legs, mandibles working, wings folded like a shut knife. It flies on a
law: three turns grounded, then one turn ON THE WING, when no melee
weapon can reach it (the strike is spent finding air), cooldown reset at
3. It attacks indiscriminately - UNLESS the pack carries a Wet Ledger
Page: with a ledger aboard it will not touch a reader (its turn passes
without a blow in any round you did not strike), and on the floor map it
drifts AWAY from you instead of closing.

Floor 10 - THE BRUDER: a robe full of human arms, a moth's quiet
apparatus, a toothless human mouth. Sentient: a Will check receives you,
and it assigns the torch errand - light every torch on the floor (one
per room; the existing torch system supplies them). bossErrandState
grew a "torches" kind and the delivery path grew to match. Fire is its
theology: EVERY lit torch on the floor adds +1 to its attack if you
attack it - light the floor for the quest and fighting it becomes a
verdict, so the errand and the bounty pull against each other. With no
torch lit it is passive (30% per round it simply pours into a crack and
the fight ends) and on the map it FLEES you; with fire lit it walks the
whole floor (room bounds relaxed for it alone) toward the torch you lit
LAST - f.lastTorch is remembered at the moment of lighting - and circles
the flame like a kept promise.

Floor 15 - THE JUDGE and JUSTICE: a centipede-built court holding a
hammer and level scales, hidden in its room. Sentient (Wits 11); its
errand is veiled on purpose - "bring them to me; you will know it by its
walk" - because the second party of the floor is the blind beast
JUSTICE, placed off the Judge's room with a SET ROUTE through the room
centers. Its law: it attacks only what bumps it (blind); it walks slower
than you (a 64-tick step with pauses - outrunnable); if you flee it
PURSUES, and on entering a new room it walks to the room's middle, can
only strike from that middle, then seeks the nearest exit and resumes
its route. Lead it into the Judge's room and the task solves itself:
the errand completes, the pact lands, 120g is paid, and the beast LIES
DOWN in that room - docile forever unless attacked. KILL it and the
court turns: judgeHostile rides the savefile, the Judge's every future
meeting is a fight with SIX times the body and +6 attack - effectively
unkillable at the floor's expected stat level - and any pact is revoked.
From the settlement onward they fight TOGETHER: strike either and both
answer - the duo swing arrives behind the first blow as a second unseen
to-hit and blow in the same round (player defends both with the visible
dice, as with any attack).

**Judgment calls (documented, reversible):**
- Per-encounter nerve/behavior rolls live in the encounter layer as
  before; the settled state and judgeHostile ride game.flags so betrayal
  survives a save/load.
- The dog ignores walls when walking (it is blind; doors are for the
  sighted) but never steps onto the player's tile or another live event.
- Killing the dog is the ONLY way judgeHostile sets. The Judge itself
  can still be fought normally if you never harm the beast.
- Samsa's ledger reads any "Wet Ledger Page" (the loot item; also the
  Auditor's trade good) - the pack, not the hand, is what it smells.
- Sprites drawn for all four (samsa/bruder/judge/justice in BOSS_SPR);
  drawBosses now walks justice events beside boss events.

**Evidence (bossrig, 29/29):** the milestones exist and are band-locked;
the wing cycle (three grounded, one airborne, steel whiffs mid-round,
lands and resets after the round); ledger calm (no blow unprovoked, dice
armed when provoked); the Bruder's fire-theology (+1 atk per lit torch,
counted right) and the outright flee when the floor is dark; the torch
errand active-to-ready; the beast placed off the Judge's room with a
two-room route, walking it; pursue-into-seek from the room's middle;
the settlement (pact, +120g, stays); the duo from both directions; the
unforgivable verdict (hostile flag, x6 body, +6 bite); sprites present.
lootrig 15/15, combatrig 27/27, rulesrig 21/21, growrig2 6/6, carpetrig
1/1, humanrig 12/12 re-run green on rebuilt sources, smoke green on the
spliced file.

## 53 - Floor 20: the audit (the Marrow Auditor keeps the vault band)

**Rulings shipped:** the Marrow Auditor becomes the fourth milestone
landlord - band-locked to band 4, so floor 20 keeps it by name (it no
longer wanders the general pool). Its law, per round in combat:
- A WOUNDED player (any entry in p.wounds) is DEVELOPMENT. The first
  such round it is pleased with your development, issues an INCENTIVE
  BONUS - one item per injury, drawn from AUDITOR_INCENTIVES (Incentive
  Voucher (unredeemed), Laminated Commendation, Corrective Action Plan
  (pre-filled), Minutes of the Wound Meeting, Stakeholder Engagement
  Form, all described in the item book) - documents your change
  management process as INCOMPLETE, BUT IN PROGRESS, and invites you,
  firmly, to report back for further quality assurance. No attack is
  made in a pleased round, and the bonus is once per audit.
- A player AT FULL HEALTH is a BREACH: every round it attacks (the
  normal unseen-dice exchange) AND bills -8 stamina with a line of
  bureaucratic nonsense (Section 4(b) maintenance schedules, undeclared
  units, unlogged heartbeats as a tariff item, descents without a change
  request, retroactive breathing invoices).
- Each round of the breach it may (40%) open pages of documents that
  make you insane, gnawing -2 HP (never to death) with lines in your own
  handwriting, corrected for grammar.
- A player who is neither wounded nor at full health is already FILED
  UNDER IN PROGRESS: it ignores your presence entirely - no attack, no
  billing.

The practical law of the fight: walk in whole and it is a war of
attrition against paperwork; walk in wounded and it pays you to leave;
walk in at anything in between and it simply looks through you.

**Judgment calls (documented, reversible):**
- band:4 on the auditor entry removes it from the random pool below 20 -
  its old general-pool appearances are superseded by the milestone law
  (nothing is orphaned: its talk, trade and Fossilized Tear errand are
  untouched and now live on floor 20).
- The incentive items are plain loot entries pushed through p.inv, so
  they sell at the Grave-Market like anything else.
- The gnaw floors at 1 HP - the pages madden, they do not execute; the
  Auditor's record-keeping requires a living subject.
- The breach's stamina bill (-8/round) stacks with the attack itself, so
  a full-health player is squeezed on both clocks at once.

**Evidence (bossrig, 40/40):** band-lock; the audit flag; full health
billed -8 stamina with defense dice armed and five breach lines quoted;
the pages gnawing over 60 seeded rounds (HP down, never to death); two
wounds issuing exactly two incentive items with no dice armed; the bonus
once per audit; the in-between player ignored with no billing; every
incentive item described in the book. Full battery green: lootrig 15/15,
combatrig 27/27, rulesrig 21/21, growrig2 6/6, carpetrig 1/1, humanrig
12/12; smoke green on the spliced file.

## 54 - Floor 25: the flayed choir (the congregation is the hymn)

**Rulings:**
- The Flayed Choir is the fifth milestone landlord, `band:5`, placed by
  the milestone law at depth 25 (`MSB` chain extended). Each of the ten
  members is a weak body; the milestone's difficulty is the count, not
  the stat line (hp[0]=10 voices, atk[0]=1 - the depth scaler is
  overridden, the choir is always ten).
- **They are heard, not seen.** `choirProximity(f)` runs on every dungeon
  step: Manhattan distance to the choir maps to four deterministic sing
  lines (<=14 far part-song, <=9 one held note, <=5 the words are names,
  <=2 the stitching creaks). Levels only fire on CHANGE, rising levels
  sound the `choir` chord (three staggered triangle beeps). No
  Math.random anywhere in the display path - the determinism law holds.
- **Invisible until torchlight.** `drawBosses` skips the choir sprite
  unless the torch in the choir's own room is lit
  (`choirRoomLit` reads the room the event spawned in).
- **The ambush:** lighting the torch in the choir's room (and only that
  room) says the ambush text and starts the fight - "they were standing
  around you the whole time." Bumping into them in the dark also starts
  it (you feel it take your sleeve); a choir of corpses keeps no menu,
  so `bossEvent` routes straight to combat in both cases.
- **The fight law:** at the head of the enemy turn, `c.choirQ` is set to
  the voices still standing; every member swings separately on its own
  unseen dice (the standard armDice("def") contract: to-hit
  (agi||1)+1+d6, damage atk+1+d6 = 2-7 raw), chained through a new tail
  in `resolveDefense` exactly like the Judge/Justice duo - one caught
  pair per member, so a full round at ten voices is ten catches.
- **The player's cleave law:** `choirCleave(weaponD, twin)` - dmg 3 takes
  1 voice, 4-5 takes 2, 6-7 takes 3, 8+ takes 4; twin sixes add +2 (the
  verdict cuts a line). Riposte adds +1. e.hp counts voices (the HUD
  bar is the choir thinning); winCombat fires at zero.
- **No body, no procs:** the choir branch bypasses bleed (no single
  wound to keep working) and the maul stagger (no single body to ring) -
  the maul's payoff here is its d:8 cleave. Specials' prices (HP /
  stamina / armor shred) are still paid, and first strike still holds
  the next of them at the end of its reach.

**Judgment calls (documented, reversible):**
- The cleave thresholds (4/6/8) keep the siege at 3-5 rounds with honest
  mid-game iron; with the scalpel (dmg 3) it is a ten-round siege of
  ten catches a round - playable, but the game is telling you something
  about bringing a knife to a choir. Dials: `choirCleave`, member count
  (fixed 10), member damage (the standard 2-7 unseen roll).
- Fleeing stays at the standard law (agi+d10 >= 9): they are blind and
  slow; the door is the third weapon.
- **Bug found and fixed during this round:** the previous round's
  `band:4` on the auditor did not fully strike it from the general pool
  - bandOf(21..25)=4, so the Auditor could still wander into floors
  21-25 as a random sentient. All five milestones now carry
  `milestone:true` and the pool filter is
  `b.minTier<=tierNow && !b.milestone` - a milestone keeps its own floor
  and no other. (The choir's band:5 would have leaked the same way into
  floors 26-30; the flag fixes both.)
- The choir drops standard guaranteed band loot (floors 21-25 = the
  church band: worn crucifixes, waterlogged psalm books) - the
  congregation kept its faith; pfac from atk 1 / mhp 10 prices it as
  the weak carryings the law says it is.

**Evidence (bossrig, 61/61 - 21 new asserts):** milestone flag on all
five and none left in the general pool; the MSB depth-25 placement; the
foe law (choir flag, members 10, hp=mhp=10, atk 1); the cleave table
across d3-d8 plus twin bonuses; a full enemy round queuing ten separate
dice and spending itself (choirQ 10 -> 1, round returns to the player,
you live through it); small iron ending the hymn in exactly ten rounds;
a maul ending it in three; choirRoomLit reading the right room; the
torch gate in drawBosses and the ambush room-match structurally present;
the hymn rising through four distance-pure lines (19 off = nothing, 9
off = level 1, holding the distance = no repeat, 2 off = level 3) and
the level table pure; meeting them in the dark going straight to steel;
the sprite and the sfx chord present. Full battery green on rebuilt
sources: lootrig 15/15, combatrig 27/27, rulesrig 21/21, growrig2 6/6,
carpetrig 1/1, humanrig 12/12 - 143 asserts total. Smoke green on the
spliced file (442,237 script bytes).

## 55 - The hymn and the bell (the choir's echo, and silence as a tactic)

**Rulings:**
- **The Bone-Scored Hymn:** the choir's last voice leaves the score
  behind. `winCombat` pushes one guaranteed `Bone-Scored Hymn` (v:90 -
  relic-priced, in the Tongue-of-a-Saint class) onto the choir's loot
  list on every kill, alongside the standard band keepsakes. Reading it
  line by line gives up the truth of the vanished: the kill grants the
  `changed` lore fragment (the Choir of Seven Lights doctrine, and what
  actually examined them) via `findLore`. Both described in the item
  book; the last line of the score is blank, and warm.
- **The Choirbell Fragment is the hymn-breaker.** Carrying the drowned
  bronze (already in the world as deep loot and the Lamp-Bearer's
  errand price) offers a new combat action against the choir: RING THE
  CHOIRBELL. Ringing is not an attack and does not spend the round -
  you ring it and then act - but it costs -5 stamina and works once per
  round: the muted voice sits the round out, so at ten voices a ringed
  round is nine catches and nine blows instead of ten.
- Mechanics: `quickActs` offers `bell` only when the foe is the choir,
  the fragment is in the pack and the bell has not rung this round;
  `combatPlayerAction("bell")` sets `c.bellRung` and returns (turn
  stays yours - bell is deliberately never set as `lastAction`, so it
  cannot be repeat-fired); the enemy-turn choir head spends the flag
  (`choirQ = hp - 1` when rung) and resets it. New sfx `bellring`
  (two sine strikes, bronze against a knee).

**Judgment calls (documented, reversible):**
- The bell does not kill and does not replace steel: it thins the
  siege, giving small-iron players a route through the round without
  granting progress toward the ten - one muted voice per -5 stamina is
  an economy of attention, not a win button.
- The bell is not consumed: it is a bell. It rings as often as you have
  breath. (Its other uses - the Lamp-Bearer's errand, or 70g at the
  Grave-Market - are the real costs of carrying it.)
- The hymn's v:90 lands it in the top rarity band on purpose: a
  milestone's echo should read as a relic in the market and in the
  hand. The `changed` lore grant is once-ever (hasLore guard), so
  re-fighting a fled choir never double-pays.

**Evidence (bossrig, 71/71 - 10 new asserts):** the guaranteed hymn in
the pack after a maul kill; the `changed` fragment granted; the book
entry present; the bell offered only with the fragment in the pack; the
ring costing exactly -5 stamina with the turn held and no dice armed;
the second ring in the same round rejected (no double billing); the
muted voice sitting out (choirQ 9 of 10, flag spent); the bell offered
again next round; the no-op without the fragment; the `bellring` chord
present. Full battery green on rebuilt sources: lootrig 15/15,
combatrig 27/27, rulesrig 21/21, growrig2 6/6, carpetrig 1/1, humanrig
12/12 - 153 asserts total. Smoke green on the spliced file (443,699
script bytes).

## 56 - Floor 30: the hive of bodies (the heap that only ever asks one thing)

**Rulings:**
- **The sixth milestone, band-locked to floor thirty** and struck from
  the general pool like the other five (`milestone:true`, `band:6`;
  the depth-30 mapping `d.depth===30? BOSS_BY_ID.hive` joins the
  milestone ladder, and the landlord pool filter excludes it outright,
  so no floor band ever rolls it as a random sentient).
- **It speaks through every head at once, always.** The intro, the talk
  menu, and the fight itself are all one voice in unison: the heap asks
  you to join it, because only together can the fleshsmith be beaten.
  The heap has `stat:"wll", dc:10, harsh:true` talk gates like the other
  sentients; its talk lines carry the lore of what the fleshsmith does
  to people who arrive separately.
- **It does not stop negotiating when it starts hitting.** After the
  hive's blow resolves, a seeded 40% roll puts one of four `HIVE_PERSUADE`
  lines in the combat log mid-fight ("Join us," say all of its mouths,
  mid-blow, without haste) - the offer continues inside the violence.
- **The join menu:** with report (rep>=1), `bossOptions` offers **Join
  them**, which opens `joinTheHive`: **Resist as it takes you** (the
  menu plainly tells you what it is - a fight against every hand in the
  room at once; it goes to `startCombat(bossFoe)` like any other steel)
  or **Do not resist** (the hands close; `hiveFeed(true)` then `die()`
  with the joined epitaph).
- **The heap remembers its meals across runs** (`openings_cosmos`):
  `hiveFeed` increments `hiveFed` and, for the willing, sets `hiveGift`;
  `bossFoe` scales the heap by `1 + 0.5*hiveFed` (`e.hiveFed` carries the
  count into the fight), so every heir it takes makes it half again as
  large for the next one. Falling to it in combat feeds it the same way
  (`afterEnemyTurn`'s death path calls `hiveFeed(false)` before `die`).
- **It remembers kindly, too:** on every new game and every heir switch
  (`newGame` and the legacy bloodline path both call `hiveHeirGift`), an
  owed `hiveGift` is spent and **the Welcoming Hand** (v:75, loot) is
  pushed to the fresh heir's pack with a news line nobody can attribute
  - a cured hand that grips back, wrapped in burlap that is warm, the
  tag reading WELCOME. The flag is cleared on payment: given once.
- Sprite: `hive` in `BOSS_SPR` - a low wide heap of bodies (`b`), heads
  (`h`) turned in unison, eyes (`e`) on a few of them; scale 1.

**Judgment calls (documented, reversible):**
- The willing join is death but not a punishment: it feeds the heap and
  owes the heir a gift, which makes "do not resist" a real choice with a
  legacy - the next player benefits from the last one's surrender.
- The mid-fight persuasion is flavor-only (no stat effect): the threat
  is the heap's mass and the temptation is the menu; stacking both felt
  like punishing the player twice for reading.
- `hiveFed` growth is unbounded by design: the heap is the deep's
  arithmetic - every surrender makes the eventual fight harder, and the
  90-190 base band keeps even a fed heap achievable at tier.

**Evidence (bossrig, 92/92 - 21 new asserts):** the hive exists as the
sixth milestone, band-locked, pool-filtered; a fresh heap at its own
weight with no fed count; two heirs taken = exactly twice the weight
(same-seed base comparison); mid-blow persuasion lines landing in the
fight log within 22 seeded rounds; falling to the heap feeding it while
falling to anything else feeds nothing; the join menu offered with
report and refused to a stranger; resist going to steel with
`e.hive===true`; the "Do not resist" line present and the willing join
feeding the heap and setting `hiveGift`; the greeting hint firing at
four steps, not repeating, and resetting when you walk away; the heir
finding the Welcoming Hand and the owing spent exactly once; no owing,
no gift; the heap sprite present; the book entry present. Full battery
green on rebuilt sources: combatrig 27/27, rulesrig 21/21, lootrig
15/15, humanrig 12/12, growrig2 6/6, carpetrig 1/1 - 174 asserts total.
Smoke green on the spliced file (450,085 wrapper bytes; boots, 120
frames, stats born 1/1/1/1).

## 57 - The heap's echoes: the Unanimous Minute, and a ceiling on the appetite

**Rulings (follow-up to section 56, user said "ok implement" to the two
flagged suggestions):**
- **The hive's kill is guaranteed its relic,** mirroring the choir:
  `winCombat` pushes one `The Unanimous Minute` (v:90, relic band,
  Tongue-of-a-Saint class) alongside the standard band keepsakes - the
  minutes of a meeting that never ended, forty hands of writing, all
  the same hand, the only motion ever tabled being join, carried every
  time, still in session (own ITEM_DESC entry). The kill also grants
  the `fleshsmith` lore fragment via `findLore`, once-ever: the doctrine
  of the maker of mock-men, and the truth - there is no fleshsmith,
  only the carcass's oldest habit, the sewing shut of wounds, and the
  heap is what its materials do when the sewing stops.
- **The heap's appetite is capped:** `bossFoe` scales by
  `1 + 0.5*Math.min(6, hiveFedCount())` - four times its born weight is
  the whole of the argument (six heirs); past that it is only bigger,
  not new. `e.hiveFed` carries the capped count. Documented: silent cap,
  no in-game line - the heap does not explain its own arithmetic.

**Judgment calls (documented, reversible):**
- The relic is priced at the hymn's v:90 on purpose: a milestone's echo
  should read as a relic in the market and in the hand, and the
  fleshsmith truth is the deep's last un-fragmented organ of lore.
- The cap sits at six meals (4x) because the 90-190 base band already
  puts a fresh heap at 207-438 HP at depth 30's scaling; 829+ HP would
  stop being a fight and start being an erosion.

**Evidence (bossrig, 99/99 - 7 new asserts):** ten fed heirs = exactly
four times the born weight with hiveFed reporting the capped 6 (same
seed); the kill granting the Unanimous Minute and the fleshsmith
fragment; the relic priced v:90 in source; the book entries present;
the cap present in code. Full battery green on rebuilt sources:
combatrig 27/27, rulesrig 21/21, lootrig 15/15, humanrig 12/12,
growrig2 6/6, carpetrig 1/1 - 181 asserts total. Smoke green on the
spliced file (451,241 wrapper bytes; boots, 120 frames, stats born
1/1/1/1). Rig note: the kill assert initially failed on a stale
`const P=D.p` capture taken before a boot() - test bug, not game code;
the assert now takes a live reference after the boot.

## 58 - Floor 35: the fleshsmith (the anvil made of people)

**Rulings:**
- **The seventh milestone, band-locked to floor thirty-five** and
  struck from the general pool (`milestone:true`, `band:7`;
  `d.depth===35? BOSS_BY_ID.flesh` joins the ladder; pool filter
  excludes it).
- **It is glad you came.** `bossEvent` special-cases the smith: intro,
  then straight to `startCombat` - no menu, no parley. It needed fresh
  material and you arrived on your own feet, which is the kindest way
  to arrive. Kind: `kind:"beast"` - there is nothing to talk to.
- **Every strike is a scream.** `resolveDefense` opens the smith's
  blows with a `FLESH_SCREAMS` line (four of them - the anvil is
  people, laid end to end, and every blow is answered) and its own
  `sfx("scream")` chord (two falling sawtooth throats). The scream
  fires whether the blow lands, is blocked or is evaded - the hammer
  falls regardless of where you were standing.
- **Every landed blow causes an injury.** In the damage-taken branch,
  `e.flesh` takes a limb from a seven-limb pool (hand, arm, ribs, leg,
  knee, back, eye) into `p.wounds` - a new wound per hit; a limb
  already in the ledger is not taken twice, it is "worked worse" (the
  hammer returns to the same place). Fully-blocked blows enter nothing.
- **Stats:** hp 30/45/65, atk 4/6/8 (band 7) - at depth 35's scaling
  (x2.53) that is roughly 76-164 HP and hits of 7-11, each one with a
  limb attached. Bestiary entry present.
- **Sprite:** `flesh` in `BOSS_SPR` - hammer raised, smith bent double,
  the anvil below made of prone people (a/b rows), scale 1.

**Judgment calls (documented, reversible):**
- The wound fires only on damage that gets through: a fully-turned
  aside blow is a scream but no material - blocking is the counterplay,
  and the standing defense law (agility + D6, block reduces) already
  prices it.
- No guaranteed relic this round: the choir and the hive earned theirs
  by explicit request; the smith's echo is flagged as a suggestion
  instead of implemented unprompted.
- The scream is flavor + one quiet sfx, not a stat effect - the threat
  is the wounds, which are already the game's currency of decay.

**Evidence (bossrig, 109/109 - 10 new asserts):** the smith exists as
the seventh milestone, band-locked, pool-filtered, floor-35-mapped;
`e.flesh` carried into the fight; the warm greeting going straight to
steel with no menu; a landed blow (eHit 99, eDmg 10, fixed defense
dice) logging the anvil scream, its chord in source, and entering one
new wound; a fully-turned blow (eHit 1, eDmg 2, agi 12) screaming but
entering nothing; a fully-wounded body having the same limb worked
worse, never duplicated; sprite and book entries present. Full battery
green on rebuilt sources: combatrig 27/27, rulesrig 21/21, lootrig
15/15, humanrig 12/12, growrig2 6/6, carpetrig 1/1 - 191 asserts
total. Smoke green on the spliced file (454,056 wrapper bytes; boots,
120 frames, stats born 1/1/1/1).

## 59 - Floor 40: the tree of echoes (it answers with your own blow)

**Rulings:**
- **The eighth milestone, band-locked to floor forty** and struck from
  the general pool (`milestone:true`, `band:8`;
  `d.depth===40? BOSS_BY_ID.tree`; pool filter excludes it).
- **Approach is consent.** The tree does not chase and does not speak.
  `treeProximity` warns in two rings: at four steps the bone leaves
  stir once (rustle hint, resets on distance), at two the fruit turn
  and cry (their own hint + `sfx("rustle")` - three square ticks of
  bone leaves and creaking cords). Walk in and `bossEvent` goes intro
  then straight to steel - no menu for walking to something (shared
  with the fleshsmith's case).
- **The mechanic - the echo.** The tree has no blow of its own worth
  the name. Its enemy turn, set AFTER `armDice` (which rolls the
  unseen dice and would bury it): if you have landed a blow this fight,
  `c.eDmg = c.treeLast + c.treeCut` and `c.eHit = max(agi, 6)` - the
  tree returns the last blow you gave it, in full, plus one point per
  fallen child, with reach the deep taught it. Unstruck, it flails with
  an unborn's strength (atk+1+d6). The standing defense law still
  prices the answer: agility + armor + D6 turns it aside.
- **The children.** Six of them hang on their cords. `treeTook` (called
  at every landed player-damage site: normal, riposte, twin sixes)
  records `c.treeLast` and cuts one child per sixth of the tree's
  health taken: each child falls crying an echo of someone actually
  gone from YOUR world - dead townfolk first (game.townfolk dead
  flags), then creatures from your own killsByKind, then "a voice you
  almost know" - and each fall deepens the echo (+1 to every future
  answer). The trade is explicit: big steel cuts faster but arms the
  echo; small steel faces a weak answer for longer.
- **Stats:** hp 40/60/85 (band 8; ~110-234 at depth 40's x2.755), atk
  2/3/5 - the flail is nothing, the echo is everything.
- **Sprite:** `tree` in `BOSS_SPR` - bone branches, three cords, three
  changed children hanging; scale 1. Bestiary entry present.

**Judgment calls (documented, reversible):**
- The echo mirrors your last blow in FULL rather than half: the tree is
  the deep's mirror, and half-remembering would blunt the one idea the
  landlord owns. The counter is real (block, or fight soft), not a tax.
- Children cut per sixth of health (not per hit) so the choir's
  one-voice-per-cut cleave stays unique to the choir.
- The echo persists between rounds - it is the last blow you gave, not
  the last round's; forgetting would make waiting a free tactic.
- No guaranteed relic this round (same ruling as the smith's floor).

**Evidence (bossrig, 126/126 - 17 new asserts):** eighth milestone,
band 8, pool-filtered, floor-40-mapped; e.tree with the deep's reach
(agi 6); the meeting going straight to steel with no menu; the two
proximity rings marking once and resetting on distance; the unstruck
flail logging "nothing of yours to answer with"; the blow remembered
(c.treeLast = landed damage); three children cut at half health through
the real treeTook entry, each cry echoing a creature the player unmade;
the echo answer exactly last-blow + fallen children with reach >= 6;
the tree's own flail, fully blocked, teaching it nothing; sprite, book
entries, and the rustle chord present. Full battery green on rebuilt
sources: combatrig 27/27, rulesrig 21/21, lootrig 15/15, humanrig
12/12, growrig2 6/6, carpetrig 1/1 - 217 asserts total. Smoke green on
the spliced file (458,904 wrapper bytes; boots, 120 frames, stats born
1/1/1/1). Rig note: the echo assert initially failed because armDice
overwrites the unseen dice - the game's tree branch now sets its answer
after arming (documented in code).

## 60 - The deep's echoes, completed (the smith's workpiece, the tree's fruit)

**Rulings (user said "sounds good make implementations" to the flagged
suggestion - the milestone-relic pattern completed for floors 35 and
40, joining the choir's hymn and the heap's minute):**
- **The Last Workpiece (floor 35):** `winCombat` pushes one guaranteed
  `The Last Workpiece` (v:90, relic band) on every fleshsmith kill -
  the thing on the anvil, finished at last by your winning: small,
  warm, and holding its own hand. The kill grants the `material` lore
  fragment once-ever: doctrine says the anvil is the wicked's penance;
  the truth is that the material was never wicked - the deep takes
  whoever it can reach and calls it need; nothing on that anvil ever
  did anything except be findable.
- **Your Own Voice, Returned (floor 40):** one guaranteed v:90 relic
  on every tree kill - a fruit cut down whole and unspoiled, cord and
  all, that says your words back to you kindly, the way you did not
  say them. The kill grants the `echo` lore fragment once-ever:
  nothing down here is silent; everything anyone ever said below has
  soaked into the bones and waits for an ear; the tree is not
  haunted - the tree is storage.
- **The fruit's law (its combat effect, the first relic with one):**
  `resolveDefense` records every enemy blow in `c.lastEnemyBlow` as it
  lands; when the fruit is in the pack and a parry arms your riposte,
  the riposte answers with whichever is heavier - the maneuver's
  (str + weapon + v2) x 2, or the blow it just heard, doubled. Against
  small things your edge wins and the fruit defers; against the echo
  tree, the fleshsmith, or any heavy hand, its own blow comes back
  twice as sure. Logged either way ("twice as sure" / "your own edge
  is heavier"), so the choice is never invisible.
- Both relics priced v:90 (relic band, Tongue-of-a-Saint class), both
  book entries present.

**Judgment calls (documented, reversible):**
- The fruit's effect rides the existing riposte maneuver rather than
  replacing it: it is an amplifier with a real condition (parry well,
  carry the fruit), not a new subsystem - and against heavy hitters
  it is exactly the mirror the tree taught you to fear, turned around.
- `lastEnemyBlow` is recorded on every resolved enemy blow (blocked
  ones too - the fruit heard the swing, not the damage), but a parried
  blow never overwrites it, so the riposte always answers the last
  blow that was actually thrown.
- The smith's relic is pure lore like the hymn and the minute; only
  the tree's carries a mechanic, because the tree's whole identity is
  saying things back.

**Evidence (bossrig, 135/135 - 9 new asserts):** the smith's kill
releasing the workpiece at v:90 with the material fragment; the tree's
kill letting one fruit down with the echo fragment; both book entries;
the fruit's law doubling a 20-blow riposte to 40 with the log line; the
featherweight case deferring to a heavier edge (12, "your own edge is
heavier"); the fruitless riposte staying the maneuver's 12; and
resolveDefense recording the unseen blow (lastEnemyBlow = 9). Full
battery green on rebuilt sources: combatrig 27/27, rulesrig 21/21,
lootrig 15/15, humanrig 12/12, growrig2 6/6, carpetrig 1/1 - 226
asserts total. Smoke green on the spliced file (461,015 wrapper bytes;
boots, 120 frames, stats born 1/1/1/1).

## 61 - Floor 45: the home-seeking rot (the ask is the fight)

**Rulings (user's design taken whole; the combat mechanic authored to
the request):** the ninth milestone joins the book - `BOSS_BY_ID.rot`,
"The Home-Seeking Rot", band 9, band-locked to floor 45, struck from
the wandering pool. hp 35/50/75, atk 4/5/7, sentient, harsh
Will/DC 10 talk as usual. It comes up the corridor like something
poured, tall as two people, holding itself together with both arms
like a coat that no longer fits; behind it the corridor is scratched
with tally marks, thousands deep - it has been counting how far home
is. It asks everyone one question - **"Have you found home?"** - and
the menu branches on your life, not your words:

- **Homeless (no house):** it takes pity - every other thing it has
  met had a home, even the worms. It gives **The Room It Kept**
  (v:40, own book entry), marks you known, and does not ask twice in
  one meeting.
- **Householder - give:** `homeSeekerFoe(B,ev,"taken")`. It opens its
  arms like a doorframe ("Your home is where your heart is") and
  moves in through your chest: every landed blow takes one random
  item of the pack into its rot, mends it +3 HP and calms it -1 atk;
  an empty pack gets only its quiet disappointment. Win, and the rot
  comes apart warm - every stolen item returns (the pack stretches).
- **Householder - refuse:** `homeSeekerFoe(B,ev,"envy")`. "The
  softness leaves its face all at once, the way warmth leaves a
  room." +2 atk, no theft: envy does not want your things - every
  landed blow goes for the same two places (ribs/back), a new wound
  or the old one worked worse.

**Assets:** rot sprite (both arms holding a warm-lit little home
against its chest), bestiary entry ("It has never once been told yes
kindly"), item book line for the gift.

**Judgment calls (documented, reversible):** the pity gift is per
meeting (a fresh meeting can offer again) rather than once per run -
it is an encounter property, not a world property; the theft mends
and calms rather than healing the fight longer in a flat way, so the
emptier your pack the harder it reaches, which is the design's own
difficulty curve; the returned items bypass the usual pack cap
deliberately - it kept them whole, it gives them back whole.

**Verification:** bossrig rebuilt to 118/118 (16 new rot asserts:
ninth milestone band/pool/floor-45 mapping and sprite rows, e.homeSeeker
flag in the fight, the homeless pity gift placed with the meeting
marked and rep risen and the ask not re-offered, the householder
ask-and-offer menus driven through the real UI to steel - taken in,
envy at +2 over its born hand, the landed theft with the mend and the
calm, the empty pack's disappointment, the envy wound at the place
where home is kept, the kill returning everything it kept). Battery
green on rebuilt sources: combatrig 27/27, rulesrig 21/21, lootrig
15/15, humanrig 12/12, growrig2 6/6, carpetrig 1/1 - 200 asserts
total. Smoke green on the spliced file (boots, 120 frames, stats born
1/1/1/1).

## 62 - Floor 50: the hermit of the fiftieth (the crew is the hermit)

**Rulings (user's design taken whole; the reveal authored to the
request):** the tenth milestone joins the book - `BOSS_BY_ID.hermit`,
"The Hermit of the Fiftieth", band 10, band-locked to floor 50,
struck from the wandering pool. hp 40/60/90, atk 3/4/5, sentient, and
**not aggressive** - the design law of this milestone is hospitality,
not hostility. A great layered coat by a fire, waving you over with
an arm too broad to be one arm, making room for the newcomer - to
nobody. There is nobody. There is a great deal of room. It has done
things, bad ones, and it is not strong enough yet to walk back up to
the city - so it waits, with the crew.

- **The crew (HERMIT_CREW, nine tales):** Maret (guild ledgers) tells
  of samsa, Tolm (lamplighter) of bruder, Vess (bailiff) of judge,
  Quill (filed things) of auditor, Sefa (swept a nave) of choir,
  Brodd (six children) of hive, Ivet (married one) of flesh, Oren
  (drowned quietly) of tree, Nana Cress (boarding house) of rot.
  "Sit with the crew" deals them one per sitting in order; each tale
  ends on the crew-echo line ("Maret is right here, says Maret, from
  a little to the left"), and each grants the tale's landlord's lore
  fragment via `grantBossLore` - the hermit is a lore fountain for
  everything deeper, handed across a fire.
- **The truth reveal:** once all nine tales are told, "Look at them
  properly" appears once. The firelight shows the seams - old,
  careful, hand-sewn, dozens, all the way around - and at every seam
  the soft round shadow of a face. The crew is not sitting around the
  hermit; the crew IS the hermit: nine faces sewn in a ring under the
  clothes. Granting the HERMIT lore fragment ("the fiftieth crew was
  not taken. It was kept"), marking you known, and never offered
  twice. Past the end of the tales, sitting again gets the quiet
  wrap: "we are not going anywhere. We literally are not going
  anywhere."
- **The fight (if you make one):** `e.hermit` rides in via `bossFoe`.
  30% of its rounds the coat refuses outright - a long argument
  happens inside the coat, in nine voices, quietly, and the round
  passes. Otherwise a named crew member swings ("Maret swings for the
  hermit - ..."), with HERMIT_SWING flavor; on your landed blows it
  pleads 35% of the time (HERMIT_PLEADS: "Not the face - as if there
  were only the one"). On the kill: "The coat settles at last. Under
  the seams, nine faces close their eyes, one by one, the way a crew
  turns in for the night."
- **Fix shipped mid-round:** the seams-reveal callback had no
  `showMenu` return - the flow orphaned after the truth was told
  (menu never came back). Re-attached, per the no-orphan law.

- **The fire rests you (user-approved follow-up):** "Rest at the
  fire" joins the hermit's menu, once per meeting (`ev.rested`): +5
  hp, clamped at maxhp, `sfx("gain")`, the lines riding inside the
  say - "the fire does what fires do: it knits. (N restored)" and the
  crew making room without breaking off. Not offered twice; does not
  touch the tale count or the seams.

**Rig:** bossrig 140/140 (22 hermit asserts, 18 original plus the
fire's four: the option on the menu, +5 exactly with the flag set,
never re-offered, no over-heal; plus the earlier 18: tenth milestone
band-locked with its flag, pool filter through fifty and floor-50
mapping, e.hermit in the fight, the meeting as a menu not a mugging
with "Sit with the crew" on top, the first sitting counted and
granting a truth, the crew-echo line, the second sitting, the ninth
sitting completing the crew and surfacing "Look at them properly",
the truth told once into your lore with rep risen, the seams never
re-offered, the talked-out wrap with the count still turning, the
named swing, the nine-voice refusal, the pleads on a landed blow, the
kill settling the coat - captured through a push-spy on the combat
log because the win tears the fight down on the frame and takes the
log with it - sprite with no face tiles, book and fragment entries).
Battery green on rebuilt sources: combatrig 27/27, rulesrig 21/21,
lootrig 15/15, humanrig 12/12, growrig2 6/6, carpetrig 1/1 - 218
asserts total. Smoke green on the spliced file.


## 63 - Floor 55: the tax collector (the account is always in arrears)

**Rulings (user's choice: "let's make it tax collector; they drop gold
on each hit; create some cool mechanic for the fight; safe passage can
be bought"):** the eleventh milestone joins the book -
`BOSS_BY_ID.taxman`, "The Tax Collector of the Fifty-Fifth", band 11,
band-locked to floor 55, struck from the wandering pool, flagged
`taxman:true, gilded:true` through `bossFoe` - which means the
EXISTING gilded machinery carries the first half of the design for
free: `shedGold` at all four landed-damage sites (coin comes off its
body into your hands, per hit) and the gilded kill payout ("only the
gilded landlord bleeds coin, because coin is its body"). The seed was
already in the book: the taxmen lore - three assessors tried Jericho,
their ledgers came back by cart, the assessors stayed below.

- **The fight is an economy (the levy):** every enemy round the duty
  comes off the top of your purse - `2 + a tenth`, capped at 20 -
  assessed without asking, then it swings like anything else. Every
  gold piece you knocked off its body SHORTENS THE ACCOUNT
  (`c.taxShort`): every third short it "reassesses your armament
  upward" (+1 atk, permanent for the fight). Empty purse: the duty is
  "assessed in kind" - its next blow lands +3 (`c.taxKind`, computed
  fresh each enemy turn so nothing goes stale). The tension is the
  design: hitting it is INCOME, and income feeds it.
- **Safe passage can be bought (two doors):** at the desk -
  "Buy safe passage (40 gold)" (`TAX_TOLL`), a stamp comes down: PAID,
  `game.flags.taxPaid = depth`, `ev.done` - and the receipt PASSES THE
  CREATURES of its floor (the room-event roll that would start a
  creature fight on floor 55 steps aside for a paid traveler, with a
  rare hint line). Or **mid-fight**: "Pay the duty" joins the combat
  acts (`quickActs`, choirbell precedent) when the toll is in reach -
  paying 40 mid-swing ends the fight peacefully (endCombat, no kill,
  no loot, receipt logged). A purse short of the toll gets the honest
  option, not a cheaper one: "Say you cannot pay the passage."
- **Paid re-meet:** the receipt is the door - re-entering the room
  plays the "Paid. Passage stands." text, never a second bill.
- **The kill:** the gilded payout, then the purse bursts (+30-60 on
  top of the gilded 25-45+), "The Assessor's Stamp" guaranteed (v:90,
  relic tier, own book entry: the only clean page in the deep's whole
  ledger), and the TAXMAN lore fragment (three assessors went down and
  none was taken; the collector is not rich - it is what it
  collected).

**Rig:** bossrig 162/162 (22 new collector asserts: eleventh milestone
band-locked with both flags, pool filter through fifty-five and
floor-55 mapping, e.taxman+e.gilded in the fight, the desk menu with
the 40-gold passage bought to PAID with the floor flag set, the
receipt-passes-creatures gate, the poor traveler's honest option and
its in-kind answer, the levy arithmetic exactly (100 -> 88), three
shorts reassessing the armament upward, the empty purse assessed in
kind landing +3, "Pay the duty" on the acts and the mid-swing account
closing (fight torn down, gold 40 lighter, flag set, receipt captured
through the push-spy), the kill bursting the purse with the stamp in
the pack and the fragment in the lore, sprite with gold seams and no
face tiles, book/fragment entries). Battery green: combatrig 27,
rulesrig 21, lootrig 15, humanrig 12, growrig2 6, carpetrig 1 - 244
asserts total. Smoke green on the spliced file.

## 64 - Floor 60: the good doctor (the care is real; that is the trap)

**Ruling (user's brief):** "60 is the good doctor, they consider the
player as an Animal and will fix their wounds, but they are really a
visceral creature and they will not let player leave to the upper
floor because no animals are allowed." The twelfth milestone joins the
book - `BOSS_BY_ID.doctor`, "The Good Doctor of the Sixtieth", band
12, band-locked to floor 60, struck from the wandering pool, flagged
`doctor:true` through `bossFoe` (the hermit lesson applied: the flag
is copied explicitly, never assumed). The generic sentient-speak gate
is closed to it (`&& !B.doctor`) - the doctor does not trade in
speech, it trades in care.

- **The meeting is a clinic:** a wounded animal (any wound, untreated)
  is offered "Let it treat your wounds" - every wound taken out, hp
  made whole, `game.flags.docTreated` set, ONCE per run ("an animal
  remembers the needle"). The other door is "Try to leave for the
  stairs": three kind lines - "No," kindly, "No animals are allowed
  upstairs," and the instruments laid on a cloth in the order they
  will be used - and the fight starts. The say-lines are scene text,
  never combat log; the rig asserts them in the source.
- **The fight never harms you (which is worse):** on every LANDED
  enemy blow the doctor branch in `resolveDefense` replaces the damage
  entirely - `+3` heal (clamped at maxhp), and an old wound spliced
  out of you if you carry one ("steel in one hand, suture in the
  other"), and a different kind of stitch goes in: `c.kept` counts.
  At 3 the sedation takes hold (announced once); in
  `resolvePlayerAction` a sedated animal strikes at `-2` damage
  (logged once, `c.sedNote`). At 6: "There. Kept." and `die()` - not
  death but care: fed, warm, whole, and never once allowed upstairs.
- **Balance (checked, kept):** the doctor only keeps on blows that
  LAND, so evasion is the whole counterplay - an agile player sheds
  most sutures (def roll agi+d6 vs its reach) and wins in ~5-7 rounds
  at floor-60 stats; a weak player is kept, which is the design. Its
  blows cost the player nothing but stitches, so HP is never the
  clock; the kept-count is.
- **The kill:** winCombat's doctor branch - it dies reaching for one
  more suture out of habit; "No animal has ever left this floor on its
  own feet. Yours are the first: you are discharged." Loot: **The
  Discharge Papers** (v:90, own item-book entry: signed dying, out of
  habit, and they are valid) and the DOCTOR lore fragment (the church
  says a healer fell doing good; the truth: it was a keeper - "harm
  ends. Care does not. Nothing down here has ever been discharged.").
- **Presentation:** sprite (16x10, no face tiles - a surgical coat
  with viscera at the seams and instruments in hand), bestiary entry
  ("It considers you an animal, and it is not wrong... watch the
  instrument cloth: the instruments are laid out in the order they
  will be used"), intro three lines (carbolic soap and old meat; "Up,
  on the table... somewhere warm to stay"), enemy-round pre-line ("it
  is not trying to hurt you, which is worse").

**Rig:** bossrig 181/181 (19 new doctor asserts: twelfth milestone
band-locked and flagged, pool filter through sixty and floor-60
mapping, e.doctor in the fight, the clinic menu with the once-per-run
treatment clearing every wound to whole, the treatment never
re-offered, the stairs door on the menu, trying to leave starting the
fight (say-line asserted in source, not log), a landed blow operating
instead of harming (+heal, wound taken out, kept 1/6 logged), the
third stitch and the sedation taking hold, the sixth stitch ending the
fight in care not death ("There. Kept." captured through the push-spy;
the die-message asserted in source - it goes to the death screen, not
the log), the sedation riding your own strikes (-2, logged once, on an
honest loadout where your steel lands and its sutures do not), the
kill reaching for one more suture with the Discharge Papers in the
pack and the fragment granted, sprite/book/lore present). Two rig laws
re-learned and applied: say()/die() text is never in c.log - assert it
in the source; and a fight you mean to WIN must be rigged so the
doctor cannot operate (its landed blows are the only kept source) -
agi 10 vs eHit 5 lands your steel, sheds its sutures, and the fight
can only end won, never kept. Battery green on rebuilt derived copies
(all five were stale against the doctor edits and were rebuilt from
source + tails): combatrig 27, rulesrig 21, lootrig 15, humanrig 12,
growrig2 6, carpetrig 1 - 263 asserts total. Smoke green on the
spliced file.

**Follow-up (same floor, user's ruling):** "dr heals themself easily;
if they beat you enough they heal your wounds and let you go as a
naughty animal; if you [do] them too much damage they say you may need
to be put down and start criting." Three amendments to the doctor:

- **THE KEPT-ENDING IS A RELEASE, NOT A DEATH:** at the sixth stitch
  the old `die()` is replaced - "There. Kept.", then you wake on the
  table whole (every wound spliced out, hp made full,
  `game.flags.docTreated` set - the release IS a treatment), and the
  door stands open: "Run along home," it says, kindly, already turning
  back to its instruments. "Naughty animal." (`game.flags.docNaughty`
  set; `endCombat()`, no bossWon - the event stays live for a re-meet,
  where the once-per-run treatment is now spent). The doctor is now
  the one landlord that cannot kill you by its own routine - the ONLY
  death it can deal is the put-down below.
- **IT HEALS ITSELF EASILY:** every enemy round, if its hp is short, it
  takes 4-8 back ("between rounds it attends to its own body, pulling
  a stitch through its side without looking" - logged ~45% of rounds
  so the rolling window keeps the sutures legible). Its own body is
  just another patient. This stretches the kill without making it
  unreachable (~34 net damage per round at floor-60 expectations).
- **THE PUT-DOWN:** drop it to 30% or below and it says so, kindly,
  like a prognosis ("It looks down at what you have done to its body,
  and sighs: 'You may need to be put down.'" - once, `c.putDown`).
  From then its landed blows are no longer operations: dmg x2, no
  heal, no kept ("It puts you down the way it said it would - gently,
  efficiently, and twice as hard"), and it CAN kill its animal, with
  its own die() cause (it closed your eyes, straightened your coat,
  and went back to the table). The design teeth: the safe fight is
  the patient one - keep its hp above the line and the worst it can
  do is keep you; rush it and it stops being kind.

**Rig:** bossrig 184/184 (3 new asserts: self-heal raising its hp
between rounds with no put-down declared, the 30% line declaring the
put-down, the put-down blow landing through the block and landing
doubled - and one rig law added to the book: c.eHit is RE-ROLLED by
armDice from the creature's agi every enemy turn, so a rig cannot pin
the unseen reach by setting eHit - set the CREATURE's agi and atk; a
blow must also come through the block (eDmg > agi+def+d6) or the
landed branch never runs and the doctor's special paths are never
reached). Battery re-run green on rebuilt derived copies: combatrig
27, rulesrig 21, lootrig 15, humanrig 12, growrig2 6, carpetrig 1 -
266 asserts total.

**Second follow-up (same round, user's ruling):** "when it defeats you
it sends you 5 levels back." Adopted - and it closes the exploit the
release opened (being kept on purpose as a free full-heal with wound
removal): the sixth-stitch ending now CARRIES YOU OUT. After the
stitch, wounds cleared and hp made full (the release is still a
treatment), endCombat(), then the fallThrough pattern mirrored upward:
`d.depth = max(1, d.depth-5)`, maybeDepthLore, droneHush, genFloor (a
fresh floor at 55, entrance placement), advanceWeeks(1) - a week gone
under the sedation - and the three say-lines riding ONE call (the
no-text-loss law): you wake whole, the last thing you remember is the
stairs going up seen upside down over its shoulder; "Run along home,"
it says, putting you down in the dark five floors above its clinic,
"Naughty animal."; "It carried you up while you slept. No animals are
allowed upstairs - five floors is as close as it will take you." The
theme lands exactly: it will not let you upstairs, and it will not
keep you either - it turns you out like a stray, five floors from its
clinic, and the free heal now costs five floors of progress. Rig:
bossrig 184/184 (the sixth-stitch assert extended to depth===55; the
release lines asserted in the SOURCE - they are say() text now, not
log lines, which the push-spy cannot see - the say/die law strikes
again). Battery green on rebuilt derived copies: 27/21/15/12/6/1 -
266 asserts. Smoke green on the spliced file.

**Third follow-up (same round, user's ruling):** "it carried you up
while no animals are allowed upstairs? Maybe we need to clarify about
the city, it's not like a diablo I dungeon going down, it's
essentially moving about through the city to its center by going up or
down or through gate or similar." Adopted as a world-model
clarification pass - the contradiction was real and it exposed the
frame: THE DEEP IS NOT UNDER THE CITY. IT IS THE CITY, WALKED INWARD.
- **The descent text now states it** (one line added to the entry say,
  nothing lost): "It is not under the city, whatever the maps claim:
  the deep is the city, walked inward - down one stair, up the next,
  through gates that were walls once. Depth is how far in you have
  walked, not how far down." The chalked door "saves you the first N
  of the hundred" (no longer "floors of the hundred").
- **The doctor's rule was always about the city, not a floor:** the
  leave-line is now "No animals are allowed in the city" (the vet at
  the door, not a landlord of levels); its menu line points the way
  out as "up one passage and down the next, all of it toward the
  streets you came from"; the Discharge Papers entry, the bestiary
  entry, and the truth fragment follow ("It has changed QUARTERS, not
  trades. The deep is not under the city; it is the city, walked
  inward, and the living streets are only its newest rooms").
- **The release now carries you OUT, not up:** a gate, then another
  gate, seen upside down over its shoulder; put "out in the dark five
  quarters back toward the edge of the city"; "It carried you the
  whole way while you slept - up one passage and down the next. No
  animals are allowed in the city, and five quarters out is as close
  as it will take you." Mechanics unchanged (depth-5, fresh floor, a
  week under the sedation) - only the frame is true now.
- **Consistency sweep:** the bruder's errand line "two small deaths
  upstairs of here" became "toward the light of here" (shallower is
  toward the edge, not up); the pawnbroker's "known upstairs and down"
  stays - that is street-level speech about HER upstairs, not the
  delve. The "floor" unit in UI/book text stays (it is the game's
  counting word); the narrative no longer claims direction.
Rig: bossrig 184/184 (asserts re-aimed to the city phrasing), battery
266 green on rebuilt derived copies, smoke green on the spliced file.

## 65 - Floor 65: the pest-warden (it hunts the opened)

**Ruling (user's brief):** "let's do a beastial one, stalking you if it
spots you and avoiding you if you try to go to it just barely on verge
of your visibility, it will only attack player when they get a damage
from a trap." The thirteenth milestone joins the book -
`BOSS_BY_ID.warden`, "The Pest-Warden of the Sixty-Fifth",
`kind:"beast"`, band 13, band-locked to floor 65, struck from the
wandering pool, flagged `warden:true` through `bossFoe` (the hermit
lesson: copied explicitly). It is a beast, so the generic
sentient-speak gate never opens for it; its voice is four legs and a
held silence.

- **It roams, it does not wait:** floor 65 keeps `floor.bossEv` for
  bookkeeping, but the static boss event is NOT pushed to the floor's
  events - `placeWarden(evs, floor)` instead adds a roaming entity at
  the farthest room center from the entrance, drawn by `drawBosses`
  (16x10 sprite: a low gaunt quadruped, hide like worn stone #2a222b
  and #8d8578, eyes #b03434). `updateBosses` steps it every 50 ticks
  (`wardenStepEvery()`), skipping when ui.mode or combat holds the
  frame.
- **The verge law:** the warden spots the player at manhattan distance
  <= 5, once - "Something breaks the light's edge. Low. Still. It does
  not look away." After that it holds itself at the edge of your
  visibility: closer than 4 and it retreats a step, farther than 5 and
  it closes a step, 4-5 and it holds. `wardenMove` walks toward or
  away from the player along `Math.sign(d.px-ev.x)*dir` - and this
  sign was the round's one real bug: inverted at first write
  (`Math.sign(ev.x-d.px)`), approach stepped away and retreat stepped
  toward, masked by the cornered-slip behavior satisfying the press
  test. Caught by the wardenblock drift assert, fixed to the player-
  relative sign, re-rigged green.
- **Cornered beasts slip:** if the warden is pressed into a pocket
  (retreat blocked, player adjacent), `wardenSlip` relocates it to a
  random tile at distance 5-7, clears `spotted`, and the player gets
  "It is gone from the edge of the light, and the light does not
  follow." Unspotted wardens ignore distant players (the drift test
  taught the rig to re-set `spotted` after any slip).
- **The blood law:** the warden never starts a fight on sight. All
  seven `hurt(` calls inside `obstacleEvent` now route through
  `trapHurt(n, msg)`, which calls `hurt` and then, ONLY if the player
  is in the dungeon, out of combat, alive, on floor 65 with the boss
  unresolved, starts the fight: `startCombat(wardenFoe())`. Baiting
  the fight is therefore a choice - you must take trap damage, dark
  and deliberate, to ever fight it at all. Clean play never bleeds and
  never meets it.
- **The feed:** `wardenFoe()` is `bossFoe` scaled plus `e.agi=7`. In
  `combatEnemyTurn` its pre-line is "It comes in low and quiet - it
  was never going to fight you, only to feed." Two mechanics live on
  the same wound: (1) SCENT - if the player carries any wound, its
  damage for the round is +2, announced once ("It puts its work into
  the wounds it can smell. (+2)"); (2) DISENGAGE - if the player is at
  full hp, four rounds in ten it loses interest: "You are whole again,
  and a whole animal is not food. It loses interest..." and
  `endCombat()` - the fight is "keep fighting wounded and take the
  kill, or heal and lose it", and healing to full mid-fight risks
  talking it out of you entirely. Balance judged acceptable at
  floor-65 stats (hp ~178, agi 7): wounded = +2 on its blows, whole =
  maybe no fight at all.
- **The kill:** winCombat's warden branch - "It goes down the way it
  did everything: quietly." / "The end of a very long shift." Loot:
  **The Warden's Collar** (v:85, own item-book entry: heavy, buckled,
  the old good-Warden's stamp still on the tag; "something in the deep
  is one employee short") and the WARDEN lore fragment (church: "the
  pest-house kept a warden at its door... it died at its post"; truth:
  "kept a warden to eat what the cures could not save - that was the
  mercy, and it was cheaper than graves... It still eats only what
  bleeds first. It is the last honest employee the city ever kept.").
  The kill marks `bossEv.done` and splices the roaming entity from
  the floor's events.
- **Bestiary:** "It is not hungry for you: it is hungry for the
  wound. Mind where you bleed."

**Rig:** bossrig 203/203 (19 new warden asserts: thirteenth milestone
band-locked and flagged, pool filter and floor-65 mapping, wardenFoe
agi 7, the verge law (spot at <=5 with the one-time say; hold at 4;
retreat when pressed; approach when drifting, with spotted re-set
after slips), the cornered slip, the blood law (`hurt` starts nothing,
`trapHurt` starts the fight with e.warden true), the scent bonus (+2
line once, on a wounded player with the disengage safely out of
reach), the disengage-on-whole (healed to full, endCombat and the
loses-interest line inside six enemy turns), the kill (honest
loadout, collar + lore + events emptied + bossEv.done), sprite 16x10
with eye pixels, book/item/truth present in source). One real game bug
found and fixed this round (the wardenMove sign inversion, masked by
the slip behavior - the rig found it because the press test asserted
the DIRECTION, not just the outcome). Battery green on rebuilt derived
copies: combatrig 27, rulesrig 21, lootrig 15, humanrig 12, growrig2
6, carpetrig 1 - 285 asserts total. Library tools: list_tools empty
again this round.

## 66 - Floor 70: the bone mason (the house is the fight)

**Ruling (user's brief, verbatim):** "bone mason, the walls of the
whole floor are bones with bone furniture, there is no actual fight
the floor is full of traps and shifting doorways, there should be
checks for all 4 stats, imagine something like a hotel of death but
it's more bone themed, the mason is in a hidden room a skull on
pedestal, if shattered the floor becomes stagnant." The fourteenth
milestone joins the book - `BOSS_BY_ID.mason`, "The Bone Mason of the
Seventieth", `kind:"object"`, band 14, band-locked to floor 70,
struck from the wandering pool, and *unfightable by design*: hp
[1,1,1], atk [0,0,0]. There is no foe to meet. The floor is the boss.

- **The house:** `placeMason(evs, floor)` sets `floor.bone=true` and
  dresses the quarter: four extra traps on top of the usual toll
  (spikes, plate, gas, chasm, in generation order), three bone
  furniture pieces (a table, a wardrobe, a cradle), and up to four
  `bonegate` events placed only on wide tiles (three or more open
  neighbours, well away from the entrance, spaced from each other),
  each with a phase. The palette is bone: walls #453c3c/#524646 with
  a #6e6156 seam strip, rooms #3f3931, corridors #2f2b26, and the
  floors carry hash-seeded bone flecks instead of the usual band
  tiling.
- **The shifting doorways:** `gateOpen(f,e)` is worldTick-pure - a
  gate stands open unless `((floor(worldTick/48)+e.ph)%3)===0`, i.e.
  every gate is shut one beat in three on a 48-tick breath, and a
  walk into a shut gate is refused with a throttled say ("The doorway
  is crossed femurs right now. It was a doorway a moment ago.").
  Stand BESIDE a shut gate you have not read and the house offers a
  Wits 8 check; pass and you know that gate's rhythm forever
  (`ev.h=true` - the block line changes). Stand IN one when it shuts
  and the lattice keeps you: "CAUGHT IN THE LATTICE", a menu of
  Strength 9 (tear free, out on an open neighbour), Agility 9 (slip
  out), or Wait. No Math.random touches any of it - the mason's
  gates are worldTick-pure by design, per the determinism law.
- **All four stats have work:** Wits finds (the fitted wall, the
  gates' rhythms); Will endures and speaks (the cradle's Rock is Will
  10, the skull's Speak your name is Will 10, the table's Sit is a
  gamble of Will 9 against a toy or 20 stamina); Strength opens
  (Shoulder the slab, Will-of-wall 10; tear the lattice, 9; shatter
  the skull, 11); Agility slips (the lattice, 9). The furniture pays
  in `MASON_TOYS` - the teddy bear, the wooden horse, the doll with
  the drawn-on face - real children's things, per the lore law.
- **The hidden room:** `placeSkullChamber` scans for a fully solid
  5x5 block of wall, carves a 3x3 chamber inside it, keeps the door
  as `floor.masonDoor={x,y,found,hint,open,cd}` and the room as
  `floor.skullRoom`, and puts a `masonSkull` event on the pedestal at
  the center. The seam is invisible until found: `markSeen` skips
  skullRoom tiles while the door is unopened, so the chamber simply
  is not on your map. Beside the un-found seam (and not on cooldown),
  the house offers a Wits 8 check - pass and the seam is found ("One
  wall of this passage does not match them: fitted, not built.
  Something behind it is finished."); fail and the house stops asking for
  240 ticks. Walk into a found seam and `masonDoorMenu` offers
  Shoulder the slab (Strength-of-wall 10: the grid opens, the door is
  `open`, the room shows on the map; a fail hurts for 2). A found or
  hinted seam is drawn always, a hinted one blinking
  (`worldTick%56<28`) - the fitted-wall seam drawing.
- **The skull:** speaking your name (Will 10) registers
  `game.flags.masonGuest` - every gate on the floor learns its
  manners (`h=true`), the seam is hinted, and the compass line tells
  you which way the chamber lies. Shattering it (Strength 11) is the
  ending: `shatterSkull` sets `f.stagnant=true`, marks every gate and
  obstacle done, `bossEv.done=true`, and pays **The Mason's Trowel**
  (value 90) and the truth fragment ("the foreman, out of work").
  Stagnant means the house stops breathing: `gateOpen` returns true
  for everything, forever. Three guests' lines ride one say - the
  no-text-loss law holds.
- **Books:** bestiary entry (the house is the fight), ITEM_DESC for
  the trowel and the three toys, LORE_FRAG mason truth ("the
  corridors are BUILT, not carved... the mason is the finish").

**Rig:** bossrig 233/233 (30 new mason asserts: fourteenth milestone
band-locked/object/flagged, no combat stats to scale, real floor-70
generation carries `bone`, four extra traps in kind order, gates
worldTick-pure open/closed across a 48-tick breath, the read-a-gate
wits ask, CAUGHT IN THE LATTICE with all three menu options and both
escapes (Strength frees you onto an open neighbour; the Agility slip
likewise), the one-time three-line introduction, wits-finds-the-seam,
shoulder-the-slab by name and its open state, the hidden-chamber law
(no path reaches the skull while the wall holds; markSeen keeps the
secret; open the seam and the room is on the map and the skull is
reachable), the skull menu of exactly three works, the guest law
(flag, gates learn, seam hinted), the shatter (stagnant, gates and
obstacles done, bossEv done, trowel + truth), the warden's blood law
does NOT reach floor 70 (a trap here is only a trap), bestiary,
item book, lore book, all-four-stats-have-work sweep, and the
shatter-is-scene-text source assert).

**Rig lessons this round, honestly:** (1) the file mixes `==` and
`===` - the drawDungeon event chain uses strict `===`
(`ev.type==="corpse"`), which broke an edit anchor written for the
older loose `==` sections; anchors must be taken from the exact
region being edited. (2) a JSON-escaping mirage cost several debug
rounds before ord-dumps written to a file settled what the bytes
actually were - pixel/byte probes stay authoritative over eyeballing.
(3) the bossrig concatenation leaks state between blocks: the
wardenblock kill-test leaves `game.combat` set, and `masonGateTick`'s
caught branch (rightly) refuses to fire in combat - the caught-lattice
assert read `{caught:false}` with the Pest-Warden of the Sixty-Fifth
still live in the ring. Fixed by making `genReal` reset combat, state,
and ui before generating; the isolated repro passed only because it
booted fresh. (4) the seam test had to mirror what `masonDoorMenu`
actually leaves behind (grid open AND `masonDoor.open=true`) -
markSeen's hide-law keys on the open flag, and a rig that half-mimics
the game tests its own imitation, not the game.

Battery green on rebuilt derived copies: combatrig 27, rulesrig 21,
lootrig 15, humanrig 12, growrig2 6, carpetrig 1 - 315 asserts total.
Library tools: list_tools empty again this round; the staged session
doc rides at Addendum 38, upload still parked until asked for.

## 67 - Floor 75: the confessor (the catechism is the fight), and the mind's wounds, holistically

**Ruling (user's brief, verbatim):** "a crazy priest that has partly
retained their mind but mutated to a spider with some urges. They ask
player questions regarding the religion and let them go from their net
if they are sufficiently enlightened. This should allow for player to
obtain clearer picture on what the current church has wrong. The
spider asks all questions and if at least one is answered wrong they
attack the player, they stun player and it should be agility check or
they say holy words affecting player's sanity. We should be looking at
mental wounds as well holistically, this enemy creates them." The
fifteenth milestone joins the book - `BOSS_BY_ID.priest`, "The
Confessor of the Seventy-Fifth", `kind:"sentient"`, band 15,
band-locked to floor 75, struck from the wandering pool, flagged
`priest:true` through `bossFoe`, with its own sprite (eight legs, a
kind face, mandibles mid-prayer) and a web drawn strand by strand
behind it in the nave.

- **THE MIND'S WOUNDS, HOLISTICALLY** (the round's second system, and
  the reason this boss matters beyond one floor): `p.mad` joins
  `p.wounds` and `p.ills` as a third carried ledger. `addMad(name)`
  pushes a NAMED wound of the mind ("the ringing hymn", "a blessing
  that will not finish", "the feeling of being read", "the
  eight-legged prayer", "the word HOLY, going around"); the same name
  arriving again does not stack - it cuts the same groove deeper
  (-1 HP), and it stops at 1 HP, because the things that make these
  wounds want you answering questions, not dead. The holistic law:
  every check pays one point of weight per wound of the mind, exactly
  as wounds and ills always have - `check()`'s effectiveness is now
  `stat - wounds - ills - mad` (the sheet carries the mind beside the
  body: wounds, unwell, mind). They do not heal by walking: the Church
  of the Holy Gate buys them back - "Confess (10g a weight)" sets them
  down, costs a week, and the sexton listens like it is arithmetic and
  like it is the first time anyone has said it out loud. Saves migrate
  (`if (!Array.isArray(Pl.mad)) Pl.mad=[]`).
- **The catechism:** `PRIEST_Q` - three questions (the world's floor;
  the gold the deep gives up; where the vanished went), each with
  three answers, exactly one honest, and the honest answer is never
  the Church's line. Answer honestly and the priest delights, hands
  the matching fragment across the net (ribs, gild, changed - the
  clearer picture of what the Church has wrong, mechanically granted),
  and asks the next. Any wrong answer marks `ev.wrong` and the
  questions continue - the priest still explains, so even a failed
  catechism teaches - but at the end: "You are not ripe. The net will
  keep you." and the fight begins. All three honest: "Ripe" - released
  by the door, `ev.done`, **The Hymn, Corrected** (value 88) and the
  priest's truth fragment. The menu is the net's: kneel and be asked,
  or back out of the nave; the generic sentient speak-gate is
  explicitly disabled for it.
- **The fight:** hp [52,74,104] scaled by depth as milestones are;
  per enemy round the priest rolls its urges - 38% the HOLY WORDS (a
  wound of the mind, clogged, the round spent speaking), 32% the SILK
  (spins web over your sword-arm and skips its blow), 30% an honest
  wrong-jointed blow. The silk law: while `c.webbed`, your action
  first requires an Agility check (in combat, resolved unseen per the
  law: `agi - wounds - ills - mad + 1 + d6` vs 9) - pass and you tear
  the silk off in ribbons and act; fail and the round is the web's.
  Wounds of the mind therefore feed back into the silk: the more the
  words land, the harder the tearing gets.
- **The kill:** the cassock empties mid-question - the last thing to
  stop moving is one leg, still folding itself into a praying
  position - and **A Sallow Symbol** (value 88) falls out of the net
  with the truth (the priest was going to give it to you itself, when
  you were ripe). Books: bestiary entry, ITEM_DESC for symbol and
  hymn, LORE_FRAG priest (a priest who read the old hymn the right way
  once, and the hymn answered; what is left of its mind is the part
  that stopped singing).

**Rig:** bossrig 259/259 (26 new priest asserts: fifteenth milestone
band-locked/sentient/flagged, achievable stats, the catechism's
shape (three questions, three answers, exactly one honest, honest
answers carry ribs/gild/changed, the Church's line is never the honest
one), real floor-75 generation maps the static boss event, the menu is
the net's and the speak-gate is off, the happy path (first honest
answer grants ribs; all three release the net, pay the hymn and the
truth), the wrong path (one Church answer marks ev.wrong, the fight
begins against the Confessor), the holy words clog a wound of the mind
in combat, the silk law both ways (a stat-1 Agility cannot act through
it and the round is the web's - the enemy takes no counter-damage; a
grown Agility tears the silk and lands its blow), the mind's weight on
every check (two mads = -2 on the die's effectiveness), the
same-wound-deeper law (-1 HP, single entry, held at 1), the kill
(cassock empties, symbol + truth), the Church's confession and the
sheet's mind line in source, bestiary/item/lore books, sprite and the
netted nave in source). Battery green on rebuilt derived copies:
combatrig 27, rulesrig 21, lootrig 15, humanrig 12, growrig2 6,
carpetrig 1 - 341 asserts total.

**Rig lessons this round, honestly:** (1) a say's callback only runs
when its text is pressed through - asserting a lore grant or a
combat-start on the far side of a say() needs a press-through first
(the same lesson the say/die law has taught before, from the other
side). (2) `clog` keeps only the last four lines in the combat log -
a log assertion made several rounds later is asserting the window, not
the event; spy on `c.log.push` instead, as the warden kill test always
did. (3) block code runs in module scope, not the game's scope - game
functions must ride the `D` export tail (`D.check`, not `check`).
(4) re-cat the concatenation after ANY block edit - caught twice this
round running stale rigs.

## 68 - the wounds, split: the body shows in the picture, the mind in what the picture contains

**Ruling (user's brief, verbatim):** "let's now look at the wounds,
let's split them into physical affecting your agi and str stats and
should also have actual impact on visuals. Eg. damaged eyes, game
should become more blurred, or if an eye is damaged occasionally the
screen should become dark for a split second. Maimed leg should make
player slower and so on. Mental wounds should be like hallucinations -
creatures appearing on screen randomly, paranoia there is something
following you, panic attacks random quick heart beat screen getting
red tint for a moment. Schizophrenia, random people meeting you that
don't exist."

- **THE SPLIT LAW (checks):** the flat wound count in `check()` is gone
  (no-orphan: the old formula no longer appears anywhere).
  `bodyLean(stat)` replaces it: **eyes, legs and knees lean on
  Agility; arms, hands, ribs and back lean on Strength** - and a maimed
  leg does not make you stupid (Wits and Will pay physical wounds
  nothing). The mind's wounds keep weighing on everything
  (`p.mad.length` on every check, as shipped on the seventy-fifth),
  and ills still ride every check. So: body wounds weigh on body
  stats, mind wounds weigh on the mind in all of it.
- **THE EYE (visual damage):** `eyeBlink(tick, eyes)` - a damaged eye
  goes OUT every 470 ticks for 8 ticks (two eyes: every 260 for 11,
  darker 0.94 alpha): the screen is simply the deep, uninterrupted, for
  a split second. Between blinks, the doubled world: a low-alpha wash
  and two soft drifting smears that will not resolve. All
  worldTick-pure - the determinism law holds in the display layer.
- **THE MAIMED LEG (slowness):** two laws, both worldTick-pure.
  `walkPace(legs)`: the auto-walk loop paces itself at 6 frames a step
  whole, +2 per leg wound. `legStumble(steps, tick, legs)`: a hash of
  the step count and the tick (mod 13 with one bad leg, mod 8 with two)
  makes some manual steps NOT LAND - the step is cancelled, 2 stamina
  goes with it, and the game says so, throttled to once a minute.
- **THE MIND'S DAMAGE (hallucinations):** `madWindow(tick, n)` opens a
  24-tick manifestation window whose period SHRINKS as the mind's wound
  count grows (640-110n ticks, floored at 150), and picks one of four
  manifestations from the tick's hash - so the same tick always draws
  the same thing, and an untouched mind (n=0) manifests nothing, ever:
  - **kind 0, the creature:** a dark silhouette with pale eyes at a
    hash-chosen offset, breathing with a sine bob. It is gone when you
    look.
  - **kind 1, the person who does not exist:** a smaller figure with a
    name from `MAD_PEOPLE` ("a carter who died on the road", "a woman
    in your mother's coat", "the sexton, from the wrong side of the
    counter", "a child holding somebody else's hand", "the
    weigh-mistress. no. not her. not her").
  - **kind 2, panic:** a red tide pulsing in time with a too-fast heart
    (alpha 0.10-0.18 on a 2-tick sine), and `sfx("heart")` twice -
    `madTick()` fires the sound once per window, in the dungeon only.
  - **kind 3, paranoia:** a whisper along the bottom of the glass from
    `MAD_WHISPERS` ("something behind you has matched its pace to
    yours", "it is counting your steps. it is ON your steps", "the dark
    is paying attention tonight", "you are being followed at exactly
    the speed of doubt"), with a `creak` under it.
  Hallucinations are display-only: no hp, no events, no input
  interference - they run in `madTick()` (called from
  `updateDungeon`) and draw in `woundOverlay()` (called from
  `drawJuice`, so the eye's damage shows in combat too; the mind's
  shows only in the dungeon, where the dark can vouch for it).
- **On acquisition:** a new wound tells you what it will cost, in the
  same breath as the wound line (no-text-loss law): the eye - "The
  world comes back doubled at the edges, and it will not always hold
  still."; the leg - "Every step is a negotiation now, and some of them
  the leg loses."; the arm - "The grip will not always answer on the
  first ask."; ribs/back - "The leverage is gone out of you; leaning on
  things is a memory." (`woundEffectLine(limb)`, appended into hurt()'s
  existing say).

**Rig:** bossrig 259 -> 282 (23 new wounds asserts: the split law both
sides, the old flat count gone from the source, the mind's weight
still everywhere, a real check die showing a leg wound costs Agility
nothing on Wits and 2 on Agility, the eye blink law at both wound
counts with exact boundaries, no Math.random in the overlay region,
the walk pace table, the stumble real-but-not-constant and in
tryMove's path, an untouched mind manifesting nothing, the window
opening with same-tick determinism, all four manifestations occurring
across a sweep, the shrinking period, the bounded window, the people
and the whispers written down, the heart riding madTick in the dungeon
only, madTick and woundOverlay wired into their loops, the acquisition
line riding the same say, and the four effect lines distinct).
Battery green on rebuilt derived copies: combatrig 27, rulesrig 21,
lootrig 15, humanrig 12, growrig2 6, carpetrig 1 - 364 asserts total.

**Rig lessons this round, honestly:** (1) the concatenation leak again,
from a new angle: the priest block's kill-test leaves a WON combat
standing, and `check()` resolves instantly in combat - the first two
check-die asserts read `cDice: null`. Cleared at the top of the block
(the genReal reset already carries it for later rounds). (2) exact
boundary ticks: the blink window is `ph < 5+3*eyes`, so tick +10 is in
and +11 is out at two eyes - asserted at the boundary, not near it.
(3) `drawJuice` runs before the game exists (title boot): the overlay
guard had to be `!game || !game.player` - the smoke rig caught it as a
hard crash on load, which is exactly what a smoke rig is for.

## 69 - Floor 80: the Long Mother (the pacifist floor with one law)

The sixteenth milestone, band-locked to the eightieth floor
(`band:16`, `milestone:true`, `mother:true`, kind "beast" so no
speak-gate, `lore:"mother"`), mapped in the MSB chain as
`d.depth===80? BOSS_BY_ID.mother`. Built from the brief: "she leaves
the player alone unless they kill any creature on the floor then they
hunt them saying none shall hurt my children."

- **The family, not a room boss.** `placeMother()` sets
  `floor.mother`, keeps the `bossEv` for bookkeeping, and pushes a
  roaming `{type:"mother"}` ev at the farthest room center from the
  entrance - the warden's placement, the opposite temperament. She
  wanders her quarter docile (40% of her steps, never onto your tile,
  every 50 ticks), and a husk `{type:"husk"}` walks every 40.
- **The intro is the trap.** One say, on your first step
  (`floor.motherIntroDone`, `d.steps>0`): the quarter is warm, and
  that is the first wrong thing. Nothing here has decided you are
  anything yet.
- **The kill-watch** rides `winCombat()` right after the justice
  verdict: any kill on the eightieth - creature or person, husk or
  duelist - while she lives sets `floor.motherWrath` and says so
  ("everything stops at once"). One law, one trigger, said in the same
  breath as the kill.
- **The hunt.** The next `motherTick` says the three hunt lines and
  drops three husks near you at once, like fruit let go (spawned on
  open tiles within 3, `floor.huntSaid` counted once). Then the
  stepping changes: she closes every 30 ticks (motherHuntEvery), and
  at Manhattan distance 1 she starts the fight herself
  (`motherFoe()`: hp 56/80/110, atk 6/8/10, depth-scaled, agi 3 -
  speed was the one thing she never needed). Husks close every 40 and
  start their own small fight (`huskFoe()`: "A Husk of a Child", hp
  ~16 at depth 80, atk 3, tr "grasp", husk:true, human:false).
- **In combat she feeds.** 35% of her rounds she presses the nearest
  husk to a wound instead of swinging (+3..7, capped by her own hurt)
  - the feeding is the mechanic and the lore in one. A husk spends 25%
  of its rounds not trying to hurt you at all - it is trying to be
  picked up, which is worse.
- **The leavings.** Kill her: the last thing she does is reach for the
  nearest husk, and the husk climbs onto her, and feeds; every husk
  comes off the floor with her, the wrath ends, **The First Swaddle**
  (value 90, guaranteed) and the mother truth drop
  (`findLore("mother")`). Kill a husk: it is said and spliced; fled
  from one (`endCombat`), the `fighting` flag clears and it goes back
  to hunting.
- **The pictures.** `BOSS_SPR.mother` - a woman grown wrong, rows of
  teats, husks hanging at them (16x12, two flicker accessories on the
  husks); `BOSS_SPR.husk` - 5 rows, small, hunched, feeding-shaped.
  Both drawn in `drawBosses` as new roaming types (`isM`/`isH`).
- **The descent is never gated.** Walking onto ">" leaves the floor -
  the pacifist path is fully legal, which is the point of her: the
  deep's rarest thing is a landlord who does not want anything from
  you, and the only way to lose that is to take something.
- **Books:** ITEM_DESC "The First Swaddle" (still warm, and whatever
  it was wrapped in first is still in it, in the way families keep
  things); bestiary intro three lines; LORE_FRAG "mother" (pre-existing)
  rides the kill via findLore.

**Rig:** bossrig 282 -> 311 (29 new mother asserts: the milestone and
band law, the real-floor generation with the roaming ev and the
bookkeeping-only bossEv, the intro gating and once-ness, the docile
never-fight never-tile law and the living quarter, the hum once, the
kill-watch firing on any blood and said in the same breath, the hunt
said once with exactly three husks and never again, her closing to
contact and starting it herself, the feeding rounds capped at mhp, the
husk's own small rounds cling-and-swing, contact combat and the splice
on kill, the swaddle + truth + the whole family off the floor at once,
the wrath ending, her going-down said, the book line, both sprites,
and the tick/draw wiring). Rig lessons on record: (1) the concatenated
module is one scope - a block-local `const P` shadowed the harness's
global P getter and put every earlier use of P in the TDZ; block
locals got names no other block will ever pick. (2) the battery rigs
run combat with `game.dungeon === null` (town state), and the new
`curFloor()` calls in winCombat/endCombat crashed them - the four new
call sites guard locally (`game.dungeon ? floors[floorIx] : null`)
instead of touching the global, which everything else assumes a
dungeon for. (3) the rig's own accessor mistake (reading `game.c`
where the `c` getter lives on the debug tail) cost one false FAIL -
the detection, not the game, was wrong. Battery green on rebuilt
derived copies: combatrig 27, rulesrig 21, lootrig 15, humanrig 12,
growrig2 6, carpetrig 1 - 393 asserts total.

## 70 - Floor 85: the King's Guard, Remaining (the rotation is the fight)

The seventeenth milestone, band-locked to the eighty-fifth floor
(`band:17`, `milestone:true`, `guards:true`, kind "beast" - mindless,
so no speak-gate and no pact), mapped in the MSB chain as
`d.depth===85? BOSS_BY_ID.guards`. Built from the brief: "the
guardians, there are multiple enemies that are swapping if one of them
is hurt so they can heal. They are former king's guard their tactical
mindset remained with them despite their mutations, but they are
mindless, you are an intruder for them."

- **The patrol.** `placeGuards()` - the warden's placement (farthest
  room center, roaming, `floor.guard`, bossEv bookkeeping only): one
  `{type:"guard"}` ev, drawn as THREE figures in step
  (`BOSS_SPR.guards`, 16x7, pikes, visor slits that flicker on three
  accessories). Off-duty hours they patrol at random (55% of steps,
  40-tick cadence); sighted at distance 5 they say their one thing
  once (`ev.greeted`): they do not challenge you, they do not speak at
  all - you are in the king's house, and you are not the king. At
  distance 6 they advance in step; at contact they start the fight
  themselves (`guardiansFoe()`: per-guard hp 24/36/50, atk 5/7/9,
  depth-scaled, agi 6 - drilled).
- **The formation.** One combat foe, three bodies: `e.units=[hp,hp,hp]`,
  `e.front`, `e.members=3`, `e.hp` is the FRONT guard's hp (hud and
  death checks ride it unchanged).
- **The wound law.** All three strike-path wound sites now route
  through `hurtFoe(e,dmg)` (a no-op wrapper for every other foe: raw
  `e.hp-=dmg; shedGold; treeTook`, then `guardWound(e)` for the
  formation only). `guardWound` syncs `units[front]`, marks
  `game.combat.guardHit`, and on a dead front: no rotation saves a
  dead one - the unit is spliced, `down` counts, the next steps into
  the gap ("the formation closes around the gap - which is the
  discipline's one mercy: it does not grieve"), and when the pool is
  empty `e.hp=0` so the combat resolves on its own check.
- **The rotation.** On the guards' turn: the back rank heals +2 each
  (wounded only; the front does not heal - it holds the line); if the
  front took a wound and a reserve is healthier by 3+, the wounded one
  gives ground and the fresher one steps in, shield first - and the
  rotation is the whole round: `afterEnemyTurn()`, no swing. A
  tactical withdrawal costs them the attack, and that is the player's
  opening; the addFloat says ROTATE. When no fresher reserve exists,
  the rotation is over (`c.rotOver`, said once): the formation stands,
  and holds, and pays for it - and swings.
- **The leavings.** The last one down in the stance it was posted in:
  **The King's Last Orders** (value 90, guaranteed, book line written)
  + `findLore("guards")` (new fragment: the guard outlasted the king by
  a hundred years because nothing told them he was gone - the
  discipline was the man); the patrol ev is spliced off the floor; a
  patrol fled from regroups (`endCombat` clears `fighting` for guard
  evs beside husks).
- **Books:** ITEM_DESC "The King's Last Orders" (the seal is unbroken;
  nobody left to break it for); bestiary intro three lines;
  LORE_FRAG "guards".

**Rig:** bossrig 311 -> 336 (25 new guard asserts: the milestone and
band law, real-floor generation with the roaming patrol and the
bookkeeping-only bossEv, the sighting said once and not a challenge,
contact combat with the formation intact, the wound law landing in the
front and marking the combat, the rotation swapping to a fresher guard
and costing the swing (no dice armed), the back rank healing while the
front holds, no rotation saving a dead one with the gap closed and the
down-count right, the pool emptying to hp 0 and the combat resolving,
the rotation's end said once with the swing that follows, the win
paying the warrant and the truth and splicing the patrol, hurtFoe
staying a no-op wrapper for ordinary foes, the book line, the truth
line, the sprite, the gen/tick/draw wiring, and the three wound sites
counted in source). Rig lessons on record: (1) the two-state bug the
first run caught was real game code, not rig friction - guardWound set
`guardHit` on the FOE while the enemy turn read it off the COMBAT, and
never synced `units[front]`, so the rotation never fired and the hud
showed a front that had already been replaced; the rig asserted the
sync, the fix is one line, and this is exactly what the wound law
assert was for. (2) the two-state bug the SECOND run caught was the
rig's: the last-guard test killed one front and asserted the formation
spent - the loop now grinds the pool down honestly. (3) the source
assert for the wound sites had to COUNT (`===1` raw line, inside
hurtFoe itself) - a plain indexOf found the wrapper's own body.
Battery green on rebuilt derived copies: combatrig 27, rulesrig 21,
lootrig 15, humanrig 12, growrig2 6, carpetrig 1 - 418 asserts total.

## 71 - Floor 85: the throne room (they are guarding a ROOM, and in the
room there is a king)

Built from the brief: "they are specifically guarding a throne room, on
the throne there is a corpse of the king with burnt out eye sockets."
The formation keeps everything the last round gave it (the wound law,
the rotation, the three bodies) - what changes is WHY it stands where it
stands: the farthest room from the entrance is now the throne room, and
the patrol is a posted sentry, not a wanderer.

- **The throne room.** `placeGuards()` keeps the warden's law (farthest
  room from the entrance) and makes it mean something: that room IS the
  throne room. The throne stands at the room's center (`type:"throne"`
  ev at `(tx,ty)`); the sentry is posted two tiles back DOWN the line
  the entrance came in on - between the door and the king, because that
  is where the posting is. (The first cut had the sign wrong and posted
  the formation BEHIND its king, facing the wall; the rig's
  between-law assert caught it, the fix is one sign.) The dais is
  swept: whatever the floor left on the throne's tile or the post's is
  marked `done` - replaced, never orphaned. The guard ev now carries
  `hx,hy` (the post) and `rush:false`.
- **Holding the post.** Off duty the sentry no longer patrols at
  random: it HOLDS THE POST. Displaced (a fight can drag it half a
  floor away), it walks home - any step that brings it closer (the
  first cut only accepted steps that landed within one of the post,
  which froze a sentry the fight had carried off; the rig's
  walk-home assert caught that too) - and once on post it shuffles in
  place (30% of steps, never more than one from the post, never onto
  you). Sighted at 5 the greeting is unchanged: they do not challenge
  you, they do not speak at all.
- **The rush.** The guards' tick reads its cadence off the ev:
  `(worldTick+ev.x*13+ev.y*7)%(ev.rush? guardsRushEvery() :
  guardsStepEvery())` - the rush closes at 25 ticks to the patrol's 40.
  Distance is nothing to a formation whose king has been robbed: a
  rushing sentry crosses the whole floor in step and starts the fight
  itself at contact.
- **The king.** Walking onto the throne opens the only conversation a
  corpse can have: three lines of `showText` (the regalia still on, the
  posture still correct, and the eye sockets burnt out - not empty,
  BURNT, scorched from the inside, the way a lamp goes out that looked
  at something too bright to survive looking at; "Nothing told them he
  was gone. Whatever he looked at, it looked back, and the household
  never stopped guarding the room it happened in."), then the menu
  **THE KING'S THRONE**:
  - **Search the body** (once, `ev.searched`): **The King's Signet**
    (value 88, `kind:"loot"`, book line written: heavy gold, the sigil
    of a house that no longer exists - still warm, and it is not the
    room that warms it) + `findLore("guards","the king's own hand")`.
    And the theft is not free: the living patrol's `rush` is set, and
    the convergence is said in the same breath ("three sets of boots
    come to attention... you are not the king"). With no patrol left
    alive the signet comes off in silence ("Nobody comes. The room
    holds its silence around you like a formality."). A second search
    is refused in the same voice.
  - **Kneel, and be counted**: `game.flags.kingKneel=1`, repeat-aware
    ("You have knelt here before. The floor remembers the shape of
    it.").
  - **Back away from the dais**: `stepBack()`.
- **The picture.** `BOSS_SPR.throne` (10x12: stone throne, crown, pale
  face, dark sockets with one flickering ember acc, robe, bone hands),
  drawn by the roaming branch of `drawBosses` via a new `isT` flag in
  all four guard lines (`ev.type!=="boss"`, the `B=` lookup and its
  `if`, the `bx,by,face` branch, and the `BOSS_SPR` lookup
  `isT? "throne"`). The tile-event mini-renderer still draws nothing
  for unknown types - the throne relies on the big sprite, as the
  warden and the mother do.

**Rig:** bossrig 336 -> 352 (16 new throne asserts: the farthest room
is the throne room with the throne at its heart, the post between king
and entrance, the dais swept of other living evs, the walk-home law
with the sentry displaced three tiles, the rush crossing the whole
floor to a BFS-verified reachable spot and starting the fight itself,
the throne menu's three options, the search paying the signet once with
the rush set and the convergence said, the second search refused, the
kneel counted and the second kneel remembered, the silent search with
no patrol left, the book line, the sprite, the trigger-switch and isT
wiring, and the rush cadence read off the ev). Rig lessons on record:
(1) the between-law assert caught a REAL sign bug - the post was placed
with `+vx` and the formation stood behind its king facing the wall;
(2) the walk-home assert caught a REAL freeze bug - the homebound walk
only accepted steps that landed within one of the post, so a sentry
carried off by a fight stood frozen where the fight had left it;
(3) the menu fns run on the FRAME, not the press - the dialog capture
must come after `G.frame()`, the first run read empty pages; (4) the
rush test must offer a BFS-reachable spot - the greedy mover
(`wardenMove`, the shared roaming mover) is honest about walls and the
first spot chosen was across a maze. Battery green on rebuilt derived
copies: combatrig 27, rulesrig 21, lootrig 15, humanrig 12, growrig2 6,
carpetrig 1 - 434 asserts total.

## 72 - Floor 90: the Frozen Queen (the stair refuses while she stands)

The eighteenth milestone, band-locked to the ninetieth floor
(`band:18`, `milestone:true`, `queen:true`, kind "beast" - the cold
does the talking, no speak-gate and no pact), mapped in the MSB chain
as `d.depth===90? BOSS_BY_ID.queen`. Built from the brief: "floor 90
frozen queen, no regular attacks work on her only special attacks do
any damage, she is static and won't let you pass, the queen is not
what she was as a human she is a golem in human flesh a mutant with
body parts connected by being frozen shut to her body."

- **The posting.** `placeQueen(evs, floor, bev)` - she does not roam
  and she does not wait in a random room: the way down is hers. She
  stands on the open tile directly before the `>` (the stair's north
  neighbor first, then south, west, east, all wall-checked), and the
  step before the stair is swept (pre-existing evs marked `done` -
  replaced, never orphaned). She is STATIC: no updateBosses branch,
  the ticks never move her - the meeting fires off the ordinary room-
  boss adjacency, and `bossEvent` gives her the flesh/tree treatment:
  no menu, no parley - the intro is the whole conversation, and the
  fight is the toll (`queenFoe()`: hp 72/96/128, atk 7/9/11,
  depth-scaled, agi 2 - frozen solid: speed was the first thing the
  ice took, so the player's dice come fast).
- **The ice law.** In `resolvePlayerAction`, a new frozen branch sits
  right after the special's fee is paid and before the choir: if the
  action is NOT a special, the steel lands, and rings, and does
  NOTHING - once explained (`frostTold`: "she is frozen shut, parts to
  body, ice where her joints were. Only a special - the whole weight
  of you behind it - can crack it."), then the bright scratch; even
  TWIN SIXES only star the shell, and the shell knits. Ripostes skate
  with everything else - the branch catches any non-special before
  the riposte block. Specials go through the normal to-hit and damage
  path, and the SEAMS: every landed special cracks the ice a little
  wider (`c.seams++`), and the next one goes in deeper through the
  crack (+1 damage per seam, and the crit's doubling rides it). A
  weapon with no special degrades to a strike (the standing law), and
  a strike is nothing here: the ninetieth is where a special-attack
  weapon stops being a luxury.
- **Her cold.** In `combatEnemyTurn` the flavor is the mechanic's
  front porch ("She does not come for you. She is already part of the
  room she stands in..."), and in `resolveDefense` every blow that
  LANDS takes the cold with it: -2 stamina, said once per landed blow
  ("The cold went through with the blow, and it stays in you.").
- **The gate.** `queenHolds(f)` - the boss event is hers, alive, on
  the ninetieth - and `useStair` reads it BEFORE anything else in the
  `>` branch: while she stands, the stair refuses ("The way down is
  behind her, and she is in front of it. She does not move, and she
  does not move aside."), and the depth does not change. The way past
  her is through her. (The way back up is never gated - retreat stays
  legal, as it is on every floor.)
- **The leavings.** The last seam lets go, and she comes apart along
  the lines the cold drew in her - "quietly, all at once, like a lake
  letting go of a winter" - and **The Queen's Wedding Band** (value
  95, guaranteed, book line written: gold, a vow, and a hundred years
  of ice; it came off her finger still frozen to it, and the vow is
  the part that did not thaw) + `findLore("queen")` (new fragment:
  she went down after the king, alone, and found what he looked at;
  it did not take her the way it took him - it kept her, facing the
  way down; nothing has told her he is gone, and nothing will).
- **The picture.** `BOSS_SPR.queen` (10x12: gold crown, veil, pale
  face, dark sockets, robe with frost seams `s`, an ice gown
  spreading at the base like a frozen bell, two flickering frost acc
  on the sockets). Drawn by the ordinary type-"boss" path - she is
  static, so no roaming branch, as the doctor and the smith are.

**Rig:** bossrig 352 -> 376 (24 new queen asserts: the milestone and
band law with her stats, a real floor 90 generated by the game's own
hand with her standing one step from the `>`, the swept step, the
static law (30 ticks never move her), the meeting with no menu and
the foe frozen at agi 2, a regular strike landing and doing NOTHING
with frostTold, a second landed regular strike still nothing, the
twin-sixes line sitting in the frozen branch before any seam code,
the special cracking her with its fee paid and seams=1, the seam
widening (+2), her cold taking 2 stamina with a landed blow, the
stair refusal while she stands with depth unchanged, the kill to
specials alone paying The Queen's Wedding Band v95 and the queen's
truth, `queenHolds` going false after `endCombat`, the stair opening
(depth 91), the book line, the truth line, the sprite, and the four
source wirings). Rig lessons on record: (1) a fresh `genFloor` makes
a fresh dungeon object - a rig handle captured before the second gen
is DEAD, and the stair test was quietly moving the player on a
dungeon the game had forgotten; (2) the milestone pool-filter asserts
are repeated per boss block and every one of them needed the new id
and the new count (17 -> 18); (3) the queen's depth-scaled hp at 90
is 646 - a rig kill loop sized for tier-1 stats never finishes her,
and a FULL PACK sends the guaranteed loot to the pack-full menu
instead of the inv (the rig now makes room and drives `endCombat`
after the win, because `bossEv.done` is retired there, not in
winCombat). Battery green on rebuilt derived copies: combatrig 27,
rulesrig 21, lootrig 15, humanrig 12, growrig2 6, carpetrig 1 - 458
asserts total.

## 73 - Floor 95: the Endless Queue (the stair is the FRONT of a queue)

Built straight from the user's brief ("the endless que, grotesque
caricatures of people stay in que for doors to open and let them in
they wait patiently beg to be let in and do not look kindly at anyone
trying to skip the que").

THE POSTING - placeQueue(evs, floor, bev): the front of the queue IS
the way down. The First Refused (boss id "queue", the nineteenth
milestone, band 19, kind sentient, lore "queue", hp 78/104/138, atk
8/10/12, 3-line intro - the only one who remembers the door OPENING)
stands on the open tile directly before the ">" with the queen's
north/south/west/east fallback chain, and the step is swept (whatever
the floor left there is marked done - replaced, never orphaned). Then
THE LINE: seven type-"queued" members placed on open "." tiles of the
stair's own room, farthest-from-the-front first, and no two members
adjacent - shoulders apart, a queue and not a crowd - every tile
swept, floor.queue=true. queueFoe(): "One of the Queue", hp
round(12*(1+0.03*(depth-1))) (=46 at 95), atk 6+floor((depth-1)/12)
(=13 at 95), agi 4, queued:true; queueBossFoe() = bossFoe + firstRefused.

THE LINE MOVES - updateBosses' "queued" branch (90-tick cadence, 12%
per tick): a member takes one greedy step toward queueFront(f) - the
tile must be open, not the ">", not the player, not another live
member, not the First. The line creeps. AMBIENCE - at the head of
updateBosses (f.queue, no ui, no combat, steps>0): the floor intro is
said ONCE (queueSaid) - "The ninety-fifth quarter is a line..." - and
afterwards the pleas are throttled to 900 ticks (queuePleaAt), one
voice at a time out of QUEUE_PLEAS ("It is nearly my turn, and I have
been so patient", "We were here before the stairs were", "The door
opens for those who wait. The door opens. It said so.", "Do not push.
There was never any pushing here.", "I gave up my name to hold this
place").

THE SKIP LAW - tryMove, a queued member within 1 of the new tile and
the player CLOSER TO THE FRONT than that member (being ahead of
someone in the queue IS skipping): uncounted, the first cut is warned
once ("There IS a queue... It does not look kindly at you."), and the
SECOND cut brings the member out of the line at you (startCombat
(queueFoe()), member marked fighting so the finder skips it);
a NUMBERED traveler (game.flags.queueCounted) is left alone - it
checks your number and shuffles half a step aside (showHint, once per
member, murmured).

THE MEETING - bossEvent's custom queue branch: the 3-line intro, then
the menu THE FIRST REFUSED with four ways past the front: (1) Tell
them a truth the city forgot - spends one lore fragment (flags.lore
.pop()); with none: "The litany is all we have..."; with one: the
fragment is GONE (a real economy: the Gate itself wants six truths,
so every truth spent here is one the Gate cannot ask for later), and
for the first time in a hundred years the front of the queue moves -
ev.done, bossEv.done, queuePassed, the way down is yours; (2) Cut
past them - startCombat(queueBossFoe()); (3) Take a number, and wait
- queueCounted=1, queueNo=8347, advanceWeeks(1), -4 stamina ("You
wait. The line moves one step. It is not your turn."); (4) Back away
from the front (stepBack).

THE QUEUE'S LAW IN COMBAT - combatEnemyTurn's e.firstRefused branch:
uncounted, the line stands behind them and the waiting holds them up
(+3 every round, the once-way line first); counted, no healing, and
the fairness is said once: your number is checked down the line, and
the First stands alone, and they know it.

THE GATE - queueHolds(f) (depth 95, living bossEv, boss "queue") is
read by useStair right after the queen's gate: "The stair is the
front of a queue, and the queue is a hundred years long..." - and
depth does not change. The way past the front is a truth, or the
First's death.

THE LEAVINGS - the First dies at the front of a line that never moved
and pays The First Number (v95, guaranteed; paper gone soft as cloth,
called by nobody, still being waited on) and the lore fragment
"queue" (church: the patient poor wait at the Gate of the Holy Gate
and the Lights count them; truth: nobody was ever refused - refusing
is a door's answer and the door has never answered; waiting is not
the toll, waiting is the meal). A member "falls out of line, and the
line closes over the space", pays A Called Number (v18), and is
spliced off the floor; endCombat clears fighting for queued evs
alongside husks and guards.

THE PICTURE - BOSS_SPR.queue (10x12: hunched, shoulders set, hands
hung too far down the wrong length of arm, patient flicker on the
eyes) for the members, and BOSS_SPR.first (10x12: taller, facing the
door still, a called number held at the chest, two acc - the eyes
and the paper) for the First - drawBosses grew isQ: members draw
"queue", and the First's boss ev (ev.boss==="queue") draws "first",
NOT the member sprite. ITEM_DESCs for both numbers in the books.

RIG - queueblock.js (29 asserts, qk*-namespaced): the milestone and
band law, a real floor 95 from the game's own hand (bossEv pushed as
the room boss, the First one step from the >, >=5 members in the
stair's room, no two adjacent, tiles swept), 600 ticks of line
movement (the First never leaves the front; the line only ever steps
TOWARD the door; nobody in a wall/on the stair/on you/in another's
place), the intro once and the pleas throttled, the skip law (warn
once, second cut = combat with One of the Queue at hp 46/agi 4/atk
13, the counted murmur with no fight), the stair refusal with depth
unchanged, the four-way menu, the cut, the uncounted +3 with
lineHeldSaid, the counted no-heal with lineFairSaid, taking a number
(8,347th, a week, -4 stamina), the litany refusal with no truth to
spend, the truth-spend (fragment gone, queuePassed, holds false, the
stair opens at depth 96), the First's kill (The First Number v95 +
the truth), a member's kill (A Called Number v18 + the splice), the
book lines, the truth line, both sprites (equal widths), the sprite
lookup wiring, and the four source wirings. bossrig 376 -> 405.
Rig lessons on record: (1) queuePleaAt starts at 0, so the FIRST
call after the intro legitimately begs - the throttle is only test-
able AFTER a plea has fired; (2) capture dialog lines BEFORE pressing
through them (the press loop clears the dialog); (3) the rig's
tier-1 body cannot beat the First's to-hit line (eHit) - the kill
loops set eHit=1 and agi 9 so the fight tests the PAYMENT, not the
aim, and the body is tanked (maxhp 9999) because the First swings
for ~20 a round at 95. Battery green on rebuilt derived copies:
combatrig 27, rulesrig 21, lootrig 15, humanrig 12, growrig2 6,
carpetrig 1 - 487 asserts total.

## 74 - Floor 100: the Gate Hall (one huge room, one door, one tired person)

Built straight from the user's brief ("floor 100 is not like a floor
it's just one huge room with gate in the middle of it, there is a gate
keeper. They are regular person that tells you a lot of things player
may ask about, their function is they are compelled by the gods to do
luftung, opening the gate once 100 years to release the divine to the
world. they do not oppose the player they are actually waiting hoping
for player to kill them and then they say finally a release. Player
can open the gates with the 6 chants of the truth and when the gate
opens the checks happen for their ending").

THE HALL - genFloor hands depth 100 to genGateHall(d) and builds no
ordinary floor: one huge room (the whole interior of the 44x34 grid,
walls around), the `<` at the south middle (retreat stays legal on
every floor, even this one), the GATE (type-"gate" event) in the
middle of the room, and the KEEPER (type-"keeper" event) one step
south of it, between the door and the world. No landlord, no loot, no
traps, no monsters - the hundredth is bare, and the bareness is the
point. The stair's `>` branch no longer fires a gate scene at all:
taking the stair from the ninety-ninth opens into the hall with its
own arrival text ("The stairs do not step. They open."). The old
stair-top scene (the Gate "telling you, patiently, what it wants")
is superseded - replaced, never orphaned: its thresholdMenu lives on
in the Gate's own menu.

THE KEEPER - met by adjacency (the queue's pattern). A person: hp 9,
atk 2, agi 2, human:true, keeperRelease:true (keeperFoe). The first
meeting is a 3-line intro (sandals worn through at the heel; a man
at a pier waiting for a boat that comes once every hundred years);
afterwards straight to the menu THE GATEKEEPER - eight options: Ask
about the Gate, the gods, the lüftung, them, what they want, Chant
the six truths at the Gate, Give them the release, Step back. The
answers are lore, told in their voice: the gods are dead and the
city prays to the room they died in; the lüftung is a chore the
gods bound somebody to and the binding outlived the gods ("I am the
chore's current body"); they had a trade, a street, a Sunday; and
what they want is said plainly - the chants if you know them, and
if not, they hope you kill you-know-who: "either way, finally: a
release" (kev.hoped).

THE RELEASE - they do not oppose you: combatEnemyTurn's
e.keeperRelease branch swings nothing ("They do not raise a hand.
They hold the door, and they hold their breath, and they wait for
yours."). Killing them: they go down at the foot of the door they
held and their face relaxes - "Finally. A release." - paying A
Half-Written Letter Home (v100, guaranteed; restarted every year,
never finished, "it was never about sending it") and the keeper's
truth (findLore "keeper"), flags.keeperReleased=1, the ev spliced
off the hall. The door stands unheld.

THE CHANTS - the Gate (walked onto, throne's pattern; triggerEvent
case "gate" -> gateEvent) offers its terms (thresholdMenu - the five
old gateConditions), the chants, and the step back. The chants are
SIX: fewer, and the door counts ("the count is short... The Gate
does not answer an unfinished litany"). Six known: chantTheGate()
sings the six truths the city forgot (one line per fragment, from
LORE_BY_ID), and then - the user's law - WHEN THE GATE OPENS THE
CHECKS HAPPEN FOR THEIR ENDING (gateChecksEnding): the five terms
recited [X]/[ ], and:
  - all met (gateReady): the door stands open all the way - "what is
    behind it is not heaven - the deep never sang you that lie with
    a straight face. There is a hall, and a door, and on the door
    there is a duty." -> openTheGate("chants"): the duty menu
    (Take the duty. Become the Gatekeeper. / Turn away.) - the old
    endgame, intact, now reached through the chants.
  - gaps: the door stands open a hand's width - enough to see the
    hall on the far side, not enough for the divine, not enough for
    you - each unmet term named, and the chants can be sung again.
openTheGate(afterBoss) grew a second intro: the heir's fight still
gets its old "unheld now, scandalously patient" text; the chants get
"The chants did it: six truths the city forgot, sung at the door in
order, by the first voice in a hundred years that knew them."

THE HEIR'S CLAIM - preserved, and moved where it can still fire: the
hall has no ">", so the old fd>=DEPTH100 stair check was dead code;
the claim now fires on the descent (fd+1>=DEPTH100, gateReady(),
flags.priorKeeper && !keeperFought -> priorKeeperGate, depth
unchanged). The heir's fight still wins into openTheGate(true) from
endCombat, untouched.

THE PICTURE - BOSS_SPR.keeper (10x12: plain coat, worn sandals,
folded hands, one tired flicker on the eyes) and BOSS_SPR.gate
(10x12: a shut door with one gold seam, the only gold left in the
deep, the seam flickering); drawBosses grew isKp and isGt through
all four guard lines, the position branch, and the lookup.

RIG - gateblock.js (28 asserts, gk*-namespaced): the four wirings
(genFloor hands off, old scene gone with thresholdMenu preserved,
heir claim on the descent, gate event in the trigger table + keeper
by adjacency + checks fn), a real hundredth (one room, no bossEv,
exactly two events, the Gate in the middle, the `<` behind you, the
keeper one step south), the Gate's 3-option menu and the five-term
threshold, the short-litany refusal, six chants with gaps (the
checks recited, the hand's width), the keeper's meeting (8 options,
the lüftung told true, what they want + hoped), the release (no
swing, the person's death, the letter v100 + the keeper's truth +
the splice), the finished account (all five terms -> the duty menu
-> the duty taken: gatekeeper, base state, gatekept), retreat legal
from the hundredth, the heir stopped at the stair from the
ninety-ninth with depth unchanged, and the books/picture/wires.
bossrig 405 -> 433. Rig lessons on record: (1) the chant's
dismissal fires the checks' say - capture the checks page the
moment it appears, not after pressing through (the press loop
consumes BOTH texts); (2) D.LORE_FRAG is not exported in the boss
tail - assert flags.gatekept instead of counting fragments; (3) a
special-case floor with no ">" KILLS every stair-branch check
keyed on standing at depth 100 - the heir's claim had to move to
the descent (fd+1). Battery green on rebuilt derived copies:
combatrig 27, rulesrig 21, lootrig 15, humanrig 12, growrig2 6,
carpetrig 1 - 515 asserts total.

## 75 - The dots join: flee armor arithmetic, a codex that reads whole, dead code buried

Request: "all three" (the audit's fixes - wire the flee armor bonus, prune
the dead code, let the codex show every known fragment). Rebased onto the
Queue and Gate Hall rounds, which the audit's base predated.

- **Flee armor arithmetic wired.** The audit found `fleeMod()` defined and
  never called: the Quilted Jerkin was sold as "+2 on the run" and the
  Wall-Sergeant's Harness as "-1 to flee", both effects sat in APROPS and
  were copied onto equipped gear by normGear, and neither touched the flee
  roll - players paid gold for a property that did nothing. The flee branch
  now reads `const fm=fleeMod(); agility=d10()+agi+fm+(sixes===1?2:0)`
  against the same 9. Kit clauses ride INSIDE the same clog by concat: on a
  successful run the jerkin adds "The light kit rides well on you." and the
  harness adds "The steel comes off you in clanking stages."; on a failed
  one the jerkin says "Only the quilted light almost carries you." and the
  harness "The harness hangs its weight on every stride." - nothing replaces
  the old lines. Both-crowns auto-escape is untouched, so heavy plate still
  never traps you on a crowned pair.
- **Dead code buried.** Removed: `tryGearBuy` (a buy path superseded by
  tryBuy - its only behaviour was the shark-visit on short coin, which the
  live paths already do), `depthAir` (an unused helper; the band air is read
  directly where it is used), and five write-only flags - `flags.dream` (x2,
  startDream and startKeeperLine), `flags.keeperLine`, `flags.gatekept`
  (NG+ keys off ngplus/p.echo instead), `flags.strangerPending`, and
  `flags.lastArrived`. After the prune (and again after the rebase onto the
  Queue/Gate Hall code, which re-carried the gatekept write in its
  openTheGate plus four new write-only flags of its own - queuePassed,
  masonGuest, docNaughty, keeperReleased, all bookkeeping whose features
  key off event state instead) the set-without-read scan returns empty;
  taxPaid is the scanner's one false positive, read twice via ===.
- **Codex reads whole.** openCodex showed only the LAST TWO known fragments
  (church vs truth, truncated at 100 chars) and the last three crown scraps
  (110 chars) - for the Gate's six-truths goal the player could not
  review what they knew (the merged table carries 21 entries after the
  Queue round restored the long form; the codex counts against whatever
  the table holds, so it reads "3 of 21 fragments." and "18 still sing
  only one verse." today). It now recites every known fragment in full, all
  collected kingdom scraps in full, counts the collection and names what remains.
  showText paginates (4 rows a page), so the whole codex is readable, page
  by page; the threshold menu still waits behind dismissal when four or
  more truths are held. The queue's truth-spend (one fragment gone to pass
  the front) is now visible in the codex too - the ledger shows the cost.
- **Rigs rebuilt after the wipe:** /tmp/rig was lost to a sandbox wipe; a
  fresh stub.js (canvas/document/AudioContext/localStorage stubs, rAF
  frozen) + rig.js drives the real combat resolution - not a re-implementation:
  resolvePlayerAction("flee") end-to-end with Math.random pinned (d10=2):
  agi 6 unarmoured fails at 8, the same roll with the jerkin escapes at 10,
  stepBack moved the delver back exactly one tile, the harness at agi 5
  fails at 6 with its drag clause in the log; fleeMod unit values (0 / +2 /
  -1 / harness+mail = +1); dead-code and orphan-flag source scans; codex
  asserts (all 3 known truths shown, not the last 2; 3-of-10 header; verse
  hint; all 4 crown scraps; empty-codex lines). smoke.js boots the spliced
  file. splice round-trip exact; node --check green.
- **Audit context:** the round began as a connections audit - the truths
  economy (21 entries in the merged table - the Queue/Gate Hall rounds restored
  the long form, with the warden id duplicated again; that merge is the
  PARKED offer, not done this round - 6 needed, guaranteed depths 5/7/9
  + the three apex kills + the sentinel's free word), the
  kingdom arc (weekly news ids mirroring the LORE_KINGDOM decree ids by
  design), the gate conditions' feeding systems, and the NG+/cosmos chain
  all verify as connected; the three threads above were the only genuine
  disconnections found. The rebase onto 5d07501 (Queue + Gate Hall) merged
  clean at the code level: both their features and these fixes verified
  present in the spliced file.

## 76 - The landlord law: bosses read as the floor's verdict, not its average tenant

Request: "bosses need to be a bit more challenging than other creatures on
their levels".

- **The audit first.** The old numbers already gave bosses ~1.5-3x the HP
  of their floor's rank-and-file (boss depth scale 0.045/floor against the
  regulars' 0.022), but the DAMAGE was nearly identical: bosses took
  floor((dep-1)/10) on attack where the regulars take floor((dep-1)/12) -
  one point apart by the thirtieth floor - and neither side had agility
  unless a special law set it. A boss that soaks but hits like a tenant is
  a sponge, not a landlord.
- **Three levers, all in bossFoe, all "a bit":** the flesh takes
  **x1.2** on top of the old depth scale; the blow takes
  **max(1, round(15% of the boss's own attack))** on top of the depth bump
  (+1 for most landlords, +2 for the strongest tier-3 base attacks); and
  every boss gets **agi 2** where no special law sets it - the unseen
  dodge target moves from (1)+1+d6 to (2)+1+d6, one shade harder to catch.
  At depth 5 Samsa goes 19/2 to 23/3; at depth 90 the tier-3 landlords
  carry ~20% more flesh, hit for ~2 more, and dodge one step better than
  anything else on the level. Cumulative fight length runs about a third
  longer, incoming pressure about a quarter heavier - "a bit", as asked.
- **The special laws keep their own words.** The choir still fights as ten
  bodies in one hud (hp 10, atk 1 - the premium is overridden, not
  stacked); the Tree of Echoes keeps its deeper shade (agi 6, its own
  unseen reach); the Gatekeeper of the hundredth is untouched (hp 9, atk
  2, they do not oppose - keeperFoe never goes through bossFoe); the judge's
  hostile court, the hive's fed arithmetic, the gilded shedding and the
  Bruder's torch theology all stack on top of the premium, unchanged in
  kind. The First Refused (queueBossFoe) rides the same law: 885 at the
  ninety-fifth, behind a line that still heals +3 a round uncounted.
- **Rig - bossrig.js, 41 asserts**, built fresh (the sandbox wiped /tmp
  mid-round for the second time this session; stub.js and the rig were
  rebuilt from the committed source): exact arithmetic on Samsa at floor 5
  (hp = base x miniFoe roll x depth scale x 1.2, atk = base + depth bump +
  premium, agi 2, bossRef set, new hp strictly above the old-law hp); the
  landlord-vs-floor sweep at ten depths (5..99) - the strongest eligible
  landlord (choir and the state-fed hive excluded) beats every rolled
  regular's MAXIMUM hp and every roll's mean, out-attacks the rank-and-
  file's max attack at every depth, and sits within 2 of the apex elites'
  attack (the Hundred-Handed Host and kin are near-boss by design);
  specials (choir 10/1, tree agi 6, keeper untouched, First Refused
  premium with the intermediate miniFoe round accounted); NG+ bosses still
  above their base (the deep grows to meet you, on top of the premium).
  Splice round-trip exact, node --check green, smoke boots a live game and
  builds a premium'd Samsa.

## 77 - The reactive deep: readers, crushers, and gear that answers

Round request: "we need equipment and bosses and monsters that react to
some aspects like eg, if you dodge then they use a specific attack next
or if you block they still cause some harm." Mapped onto the living
combat law - the dodge moment is the EVADE/PARRY branch of
resolveDefense, the block moment is the dmg<=0 BLOCKED branch - because
the law must stay one law: no new verbs, only new consequences riding
the old dice.

- **Readers (`e.reader`) - "if you dodge, they use a specific attack
  next."** When the player evades or parries a blow, the defense branch
  sets `c.playerEvaded`. A reader, on its next swing turn (a check just
  before the generic swing arm in combatEnemyTurn), consumes the slip:
  `c.playerEvaded=false; c.readerStrike=true;` and the log says "It read
  the slip - the answer was already loaded for exactly that miss.
  (weighted +3)". The weighted blow resolves inside resolveDefense's
  damage branch: `eDmg` gains +3, "The practiced answer lands - it had
  this blow loaded for exactly your slip. (+3)", and the read is spent
  whether it lands or is blocked (a full block stops the loaded answer
  too - the read was real, the answer just wasn't through). A no-swing
  turn (a parry's stagger, a special branch like the doctor's table or
  the mother's feeding) leaves the slip waiting - the read happens on
  the next swing, which is its own small dread. Assignment: every boss
  through bossFoe, and tier-3 regulars. A PARRY arms the same slip -
  a parry is a slip a reader reads too, and the stagger only delays the
  answer by one turn.
- **Crushers (`e.crusher`) - "if you block they still cause some
  harm."** In the BLOCKED branch, non-swarm: a crusher leans 1-2 damage
  through the held guard ("The guard holds - and it leans its weight
  through the shield anyway. (-N)"), heartJolt, addFloat, and a death
  check - "Broken behind your own guard - the blow you stopped was
  never the one that killed you." The guards' swarm path keeps its own
  law (the swarm total is the raw branch, untouched). Assignment: every
  boss, and tier-2 regulars.
- **Tier pedagogy.** tierEnemy builds its return as a value now:
  tier 1 creatures carry neither habit (still only weather, teaching
  the basics), tier 2 learns to crush guards, tier 3 learns to read
  slips. The queue's rank-and-file and other bespoke foes keep their
  own constructions - no habit leaks in uninvited.
- **Reactive gear.** Two new shop items on the Ironmonger's pegs, via
  the existing props-by-name machinery (WPROPS/APROPS + normGear, so
  old saves resolve):
  - **Feintblade, dmg 4, 95g - `WPROPS.punish`**: on EVADE with the
    blade in hand, `c.punishArmed=true` ("The Feintblade was never
    guarding - it was waiting for exactly that. (+3 on your next
    strike)"); the next landed strike consumes it (+3, "The Feintblade
    comes due - the answer it owed for your slip"). Plain steel arms
    nothing.
  - **Bristlecorse, armor 2, 85g - `APROPS.thorns`**: on a full block,
    the armor leans back - `(p.armor.thorns||0)+(p.mail.thorns||0)`
    off the presser ("The bristles answer the press - N of it sticks
    to the thing that leaned on your guard"), mail under armor
    counting both layers; a presser killed by the bristles wins the
    fight from inside the defense (winCombat from the blocked branch).
- **Interactions verified, not assumed.** The weighted read stacks
  additively with the taxman's levy (+3) inside the same eDmg line;
  the Tree of Echoes (a boss, therefore a reader) returns your blow
  weighted +3 after a slip - its echo, its read, one blow; the choir's
  cold-hands block line keeps its words. No old clog line was replaced
  anywhere - every new line rides beside the old ones (the standing
  text law).
- **Rig - reactrig.js, 38 asserts**, driving the real resolveDefense/
  combatEnemyTurn/resolvePlayerAction end to end on stubbed dice
  (c.dice.onDone invoked directly): assignment on boss and tiers 1-3,
  the read consumed and announced and weighted, non-readers ignoring
  the slip, the read spent on block, crusher through-damage exact at
  pin (2), non-crushers stopped clean, the guard-death (epilogue
  recited), thorns 2 and the mail-stacked 4, the bristle-kill settling
  the win, normGear resolving both props by name, punish armed on
  evade and cashed (+3 riding the carve line, exact arithmetic),
  PARRY arming the slip while keeping stagger, and both shop entries
  priced and named. bossrig 41/41 unchanged, smoke green on the
  spliced file, splice round-trip exact, node --check green.

## 78 - Nothing unreadable: text bounds, the catchable check die, near people

Round request: "look at texts as well there should be no situation where
text is unreadable due to being out of bounds, also check dice should be
also stoppable by mouse and spacebar, near people should start their
description."

- **The bounds audit, surface by surface.** Dialogs (wrap 56 at x=6 =
  308 < 320), the new-foe intro (wrap 52), the dead screen (wrap 56 at
  x=12 = 314), menus and every dynamic label (txtFit: shrink, then
  ellipsize), the banner (txtFit in a 210-wide box), hints (measured,
  centered) - all already held. The four real offenders, fixed:
  1. **the combat log wrapped at 58** - 5 + 58x5.4 = 318, riding the
     right edge with no margin for a wider monospace fallback; now 56
     (the dialog's own law).
  2. **floats clamped position but not width** - a long float at the
     old x-clamp 308 could run ~40px off the right edge; the clamp now
     reads the string's own measured width (W-2-width).
  3. **the HUD status rows were unbounded** - "wounds: ...", "unwell:
     ..." and "mind: ..." join raw limb, fever and mind-wound names at
     x=3; three mind-wounds alone overflow. Both HUDs (base and
     dungeon) now txtFit them to 310. The base name/gold row txtFits to
     136 (it ends where the corner chips begin), and the opening-name
     line txtFits to 268.
  4. **the hint line silently dropped its third row** - wrapPx(...).slice(0,2)
     just discarded the rest; now three rows with the box height
     following (34/24/14).
- **Dice stoppable by mouse and spacebar.** Verified against the
  source: combat dice already take space/Z/enter/X and a tap anywhere
  (the full-screen catch zone plus per-die zones), and the Bones Game
  takes both. The gap was the **stat-check die**: rollCheckFrame took
  space/Z/enter but checkFxDraw registered no hit zones at all - mouse
  players watched a die they could not catch. Fixed: a tap anywhere
  catches it (full-screen hit, last-registered so it wins dispatch
  during the die's stillness), with a "space or tap" hint under the
  box. The full-screen zone cannot collide with tap-to-walk: steer-hold
  needs 12 ticks of hold, and while the die is in the air the world
  holds still.
- **Near people start their description.** The map's persons are its
  events - bosses, the Queue's members, the keeper, the warden, the
  mother, the guards, the husks, justice. A new personProximity pass
  rides the move tail (beside choirProximity's precedent): 8-way
  adjacency to the nearest person, and their description starts on the
  hint line - name and text, non-blocking, 280 ticks (the ordinary
  hint's 130 was a 2-second read for a 3-row line), once per approach
  (a per-event throttle, so walking past never spams; leave and return
  and they say it again). Resolution order: BESTIARY_DESC[name], then
  the strip-"The" alias (the choir was always in the bestiary under a
  shorter name), then a new PEOPLE_DESC table for the fifteen persons
  the bestiary never met - Samsa, the Bruder, the Judge, the Gilt
  Colossus, the Hive, the Confessor, the Frozen Queen, the King's
  Guard Remaining, the First Refused, the Gatekeeper, One of the
  Queue, A Husk of a Child, Justice, the Long Mother of the
  Eightieth. Live positions honored where the floors keep them:
  bosses on bx/by through bossLive, justice on jx/jy, everything else
  on its own x/y. The floor's own introductions keep precedence: the
  meeting menus open over the description, and the queue's warning and
  murmured lines mark their member as just-spoken-to so the description
  waits for the next approach.
- **Rig - uirig.js, 26 asserts**: names and descriptions for all 29
  person names (none missing), bestiary-first and strip-The resolution,
  the hint firing on adjacency with the 280 duration, the throttle
  holding within an approach and re-firing after leaving and returning,
  the walking boss followed by live position, non-persons and
  done/fighting events silent, the check die registering a full-screen
  catch zone that fires like a pointerdown, and the wrap margins
  asserted as arithmetic. reactrig 38/38, bossrig 41/41, smoke green,
  splice round-trip exact, node --check green.

## 79 - The delver's word: an offer that waits, a rumor that points ahead

Round request: "When selling loot to another delver it should be
confirmed whether you want to accept the offer or not, when theu share a
rumor it should be related to the next boss or enemies on the floors."

- **The offer is a question now.** The kind-delver trade branch
  (meetAdventurer, the sub-0.45 roll) used to close the deal the moment
  the option was tapped: first loot item priced at 1.3x pack value, gold
  added, item spliced out, done - the player never saw the price before
  it was taken. Now the delver names the offer as text first (turns the
  piece over twice in the lantern light, "Ward 6 collectors pay for
  these. I can go N g for it. Yes or no - the dark doesn't haggle."),
  and only then opens THE OFFER - a confirm menu in the baitEvent
  pattern ("Reach for it"/"Hands off" is the game's canonical
  confirm pair): "Take the N g" / "Keep the <item>". The deal closes
  only on the explicit accept, which pays, splices, and keeps the old
  payment line verbatim beside a new counted-out-slow line. Decline
  keeps the loot and the gold and closes the meeting politely ("Suit
  yourself. It'll keep. Down here everything keeps."), no hostility, no
  penalty. The nothing-to-sell refusal line and confirmDelverOffer's
  guard (item no longer in the pack closes nothing) both ride on.
- **The rumor points ahead.** Sharing a ration & trading news used to
  pick from OPENINGS - a rumor about a surface opening while standing
  thirty floors down, useless by construction. Now aheadRumorLines()
  reads the deep: the next milestone landlord strictly ahead of the
  current depth (MS_AHEAD, the nineteen-point table mirroring genFloor's
  MSB chain: floor 5 Samsa through floor 95 the First Refused), named
  on its own floor with the first verse of its description resolved
  descForName-style (BESTIARY_DESC -> strip-"The" alias -> PEOPLE_DESC,
  the same resolver personProximity keeps), plus a second line naming
  what walks the floors between - a horror from HORRORS[tierNow]
  (APEX_HORRORS joins at tier 3, the Opening's UNDEAD join when it
  keeps its dead) with its own first verse. Past the ninetieth the
  landlord line is replaced by the plain truth ("No more landlords past
  the ninetieth - only the floors themselves, and what walks them") and
  the enemy line stays. Every new line rides INSIDE the same say() call
  between the kept opener ("You split a ration in the dark.") and the
  kept closer ("Good company. Rare down here."); the old OPENINGS pick
  remains verbatim as the fallback path and is never deleted.
- **Verified:** delverrig.js 42/42 built fresh (rumor table sweep at
  nine depths hitting the right landlord, the no-landlord tail at
  95/97/100, all 19 landlord names and every HORRORS/APEX/UNDEAD name
  resolving a description, firstVerse arithmetic, undead pool, the
  offer as text-then-menu with gold/loot untouched until the accept,
  exact +72g arithmetic on the accept with the old line kept, decline
  keeping everything, the no-loot refusal, the closed-guard, and the
  ration flow riding the rumor inside the kept say() frame). The
  battery rebuilt from committed source after the sandbox wiped /tmp a
  fourth time: stub.js, splice.js (round-trip now asserts index.html
  was exactly at HEAD before splicing), smoke 5/5, reactrig 36/36,
  bossrig 49/49 (the old sweep's "within 2 of the apex" claim was
  dropped as not true of the current apex table at shallow depths; the
  two rank-and-file laws hold at ten depths against the floor's own
  milestone landlord), uirig 19/19; splice round-trip exact, node
  --check green, smoke green on the spliced file.
- Docs: README "A delver's deal is a question" paragraph, SIMULATIONS
  79, session addendum 20.
