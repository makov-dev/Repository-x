# OPENINGS — Delvings of Old Jericho (draft)

A gritty, pixel-art fantasy life-and-delve game in a single self-contained
`index.html` — no dependencies, no build step. Open the file in any modern
browser to play.

Dead hazards, dead spouses' lamps still lit, and no time limits. Jericho is
patient. You shouldn't be.

## Running it

Open `index.html` in a browser (double-click, or `python3 -m http.server` and
visit `http://localhost:8000`). Everything renders to a 320x180 grid on a
960x540 canvas (3x internal resolution, `image-rendering: pixelated`):
the pixel-art stays deliberately chunky while every glyph of text is
rasterized sharp at 27px, all art drawn procedurally in code — the
camera rides close to the hero (1.5× zoom, roughly 27×15 tiles on screen) and
darkness gathers in the screen corners, thinning toward the middle. On touch
devices the game auto-enters fullscreen when you begin (the **FS** chip in the
top-right corner toggles it manually). City buildings are drawn as pixel-art
façades: lit windows, doors, striped awnings, guild banners, the tavern's
swinging lantern, chimney smoke, and the arched Gate of Openings. It keeps its
own **shadow and light**: buildings stand clean on their stone footings with
no painted ground shadow, **lampposts**
stand at the road's edge - dark iron posts with a small glass lantern hanging
under a crossarm, its flame flickering — and their light pool visibly brightens
the street tiles around them, pushing the dark back in a warm radius; windows
and dungeon torches glow
additively onto the stones, and the hero, the townfolk, monsters and even
corpses each cast a foot-shadow on the ground. The delve is lit to be read:
a lantern-glow follows you, seen floors stay visible, stairs down blaze with a
pulsing gold rim and a **▼ compass** in the HUD points to the nearest one,
and each opening's Gate arch burns with its own light. Each opening **hums its
own drone**, and the drone sinks lower and darker the deeper you go. **Depth changes the
air** — deeper floors shift from cold blue-violet through bruised purple to a
deep red mine-gloom. In a fight **the music is your heartbeat**: a slow calm
lub-dub when you are whole, pounding faster with every wound and **skipping a beat whenever steel or claw
actually finds you** — and after a kill **it settles in stages**: the beats
fall further and further apart, each one quieter, an audible unwinding until
silence takes the room back. At your death it stops dead the instant you do.
You can see the heart too: **with every beat the edges of the world pulse a
thin blood-dark**, subtler at full health, tightening as you bleed.
In the quiet between fights **greed gets a heartbeat of its own**: a quicker,
thinner, higher echo that rises in your ears as you close on treasure you can
see — and the first time it ever happens, the game tells you so: **your ears
start to ring. Something worth having is close.** Learn the sound once and it
is yours forever, the way a gambler knows a coin's weight by ear; the treasure
answers by **glinting** — a small light snapping off it in time with the ring.
And the dark can be heard before it is found: **near an undiscovered
secret wall the drone muffles and thickens**, like walking into wool, and
clears the moment the hidden thing gives itself up. And every stair down
costs the world one breath: **the whole drone falls quiet as you step
through, then rises again behind you** — the way down announced in stone
instead of words.
And Jericho
breathes: pigeons flap along
the rooftops, a steady drizzle crosshatches the streets and the rain checks
the rooftops, fog rolls off the avenue, and the whole thing hums. Something
can creak, too: each floor hides a thing that never announces itself — the
closer you stray, the more the walls grumble about it.

Rooms keep **screws loose in the world**: now and then a floor holds a
**sealed stair** (break it open on Strength, or rig it with Rope & Hook and
drop two levels in one step) or a **door with no wall around it** — a way
into hidden Openings you can force open if your Will holds, or chalk and
wake up later. Chalked doors appear at the Gate of Openings, forever after:
**The Maw Behind Plaster**, **The Debt Vaults**, and **The Ninth Seam**.

The streets are **inhabited**: named folk with a trade and a family line walk
purposefully from one door to another at an honest walking pace and slip
inside. The streets are strewn with **trash** - bottles, rags, crates, bones,
blown leaves in the gutters - and **cooking fires** burn at the doors of the
Lamp, the Grave-Market, the Guild Hall, the Washhouse and the Tallowworks
(a pot steaming over the tavern's). Walkers sometimes divert to a fire instead
of an errand: they stand by it, idle, warm their hands, and only then move
on - or wander off entirely. Tap one to get a look —
name, age, trade, and what they think of you. At first you are furniture with
pockets; kept at it, they glance, nod, eventually say "Morning, [your name]",
and in time greet you by title. They **age**: elderly townfolk can die
mid-errand, the news spreads, and the Church of the Holy Gate will bury them.

The city itself is **alive around you**: the folk come from somewhere and go
somewhere. **The Stacks** (four grim tenements) house them, and the
**Washhouse, Bone Carver, Tallowworks and Pawnbroker** employ them — each
walker is assigned a home and a bench, and spends the day commuting between
them, disappearing inside for a while, then emerging on the opposite errand.
Tenements hang their laundry in the drizzle; workshops show a painted trade
sign. Walk up to any of them and go in: you'll be told what the place smells
like and exactly who lives or labours there today.

## Controls — arrows/WASD to walk, hold-your-finger steering, no overlays

The whole game is played **directly on the screen** — no virtual pad, nothing
covering your view; the canvas is the only control surface.

- **Keyboard (primary): hold to walk.** Arrows or WASD — hold a direction and
  the hero keeps walking, steady pace, one tile at a time; tap for a single
  step. Held arrows/WASD also scroll menus (and they repeat cleanly, no
  drift). **Z/Enter** confirm, **X/Esc** back, **M** map, **F5** quicksave.
- **Touch (primary): hold a finger, you walk toward it.** Press anywhere on
  the map and the hero walks in the direction your finger sits relative to
  him — keep the finger right of him and he keeps going east; drag it above
  him and he turns north; bring it onto him and he stands. A faint gold ring
  marks your finger while you steer. Tap-to-walk still exists: tap a tile and
  he paths there, tap a building to be walked to its door and inside, tap
  the up/down stairs and he walks there and **climbs/descends** for you, tap
  a neighbour and he walks over and **they talk** — no Z needed for any of it.
- Walking rich (70g+ on you, or 80g+ in loot) can attract **muggers of
  your own trade**: pay a tithe, show steel, run, or fight — street
  fights end back in the street.

Every label and description is fit to its box: long option text shrinks
instead of being cut mid-word, menu descriptions wrap onto a second line,
and hints wrap rather than truncate — nothing you are offered goes unread.

- Walking rich (70g+ on you, or 80g+ in loot) can attract **muggers of
  your own trade**: pay a tithe, show steel, run, or fight — street
  fights end back in the street.
- Running out of coin mid-purchase does more than embarrass you: somewhere
  outside, **a loan shark** has already noticed. His arithmetic is simple
  (100 in, 300 out, collected after your next delve).
- **Click / tap the map** → the hero walks there (pathfinding handles walls;
  in the city, tapping a building walks you to it and takes you inside).
- **Click / tap dialog text** → advance it.
- **Click / tap a menu option** → pick it (**tap / X back** corner = cancel).
- **Click / tap a combat action** (Strike / Special / Flee…) → do it.
- In combat the rolling dice are caught with **Z, X, SPACE, or a tap anywhere on the screen** — each tap/space stops the next die; the Bones Game stops on a tap of the table (or space).
- **BAG** chip (top-right) opens your pack anywhere: wield/weapons, wear/armor,
  eat food, drop items, or just read what everything is. Bought weapons and
  armor go into your pack and auto-equip; the old ones drop in beside them.
  The carry limit is hard: when a find won't fit, the game asks what to
  **drop for it** — nothing vanishes without your say-so.
- **Options you can't take don't exist**: no rope, no "use rope"; no antitoxin,
  no "drink antitoxin" — menus only ever offer what is actually on the table.
- In a delve: on-screen chips **DESCEND / ASCEND / CLIMB OUT**, **MENU**,
  **MAP**; **SAV** quicksave and **FS** fullscreen live in the top-right corner.
- **SND** chip (top-right, next to SAV/FS) toggles all sound.
- Title and death screens: tap / click or **Enter**.
- **Right-click** = cancel/back (mouse).

Gamepad still works for those who want it: d-pad/left stick walks (held =
keeps walking), A=Z, B=X, START=Enter, SELECT=Esc, Y=map. Tapping Z/X,
pressing any movement key, or steering the finger cancels an auto-walk in
progress.

## The look — Kingdom (of the old side-scrollers), played top-down

The screen is painted for mood like that game, not sprite-swapped: a **day
that really passes** over Jericho (ninety seconds of play per day)
cross-fades the city from a pale washed noon through burning amber dusk into
cold blue-black night and out again. Night is **deep** — the tint goes well
past halfway — and the town answers it: **house windows light up one by one
as the dark falls** (yellow panes with a soft glow, more of them lit the
darker it gets, most going cold again by dawn). **There is no shadow over
a light** — the drifting cloud-shadow pass is gone for good, buildings cast
no painted ground shadow at all (the soft ellipse that used to pool in front
of every house read as a stain and was removed), the lamp
posts were set where no building's cast shadow could reach them (and lamp
light is painted over shade regardless), so nothing in this city dims
a lamp it does not own. Lamp posts and cooking fires spread
**wider pools of warm light** at night; your hero carries a small
flickering lantern — the only circle of world you own when the tint drops;
interiors and the delvings live under a permanent cold-evening lift, so the
deeper you go the more your lantern means; the whole frame is finished with
a soft vignette and a faint film grain. The **GATE OF OPENINGS is a
gatehouse now, not a portal**: twin battlemented towers with ashlar
bond-lines and arrow slits, a carved round arch with its stone ring, closed
oaken doors iron-banded and riveted, portcullis teeth hanging in the dark
of the passage, a torch sconce burning at each jamb, a stone plaque with
the cut-gold sigil of the opening (no glow — it is carved, not
supernatural), and a red banner on the north tower. Roads and gravel are
**cobbled** — hashed pixel noise stones them in. HUD, menus and dice stay
un-tinted and crisp above the weather of light.

**The people are drawn Curious-Expedition-style** (the first game, the one
with the pixels): every human in Jericho — hero, townsfolk, door-keepers,
spouse, stranger, the adventurers who cut at you in the dark — is a
hand-laid string-art figure, roughly twelve by fifteen, with a **strong
dark outline poured around the whole silhouette**, a **big head** under a
hat or shawl or bald fringe, a **1px eye pair and mouth**, and garments in
three tones (base, shade, light edge) on a warm earthy palette with
saturated accents. People are **signature-readable at a glance**: the hero
wears a **full steel helm** (rounded dome, dark visor slit, two pale
eye-glints — no hat, the deep took that fashion), an umber coat, a pack and
a hanging lantern; the
worker has a flat cap and rolled sleeves; the women wear shawls over long
dresses; the elder paces with a white fringe and a cane; the gate sentinels
stand in aprons; the bandit adventurers come bandana'd with hatchets. And
nobody in Jericho dresses well: every coat and dress carries **sewn-on
patch squares in a contrasting cloth**, and every hem is **tattered** — gaps
in the last row of cloth that the poured outline reads as rags. The hero
turns as you move (four facings, two-frame walk — a **passing pose** with
the feet together and a **wide stride**, the side step scissoring one foot
ahead and one behind, with a 1px bounce on the stride), townfolk bob as they
loiter, and the stranger is the same figure greying out with its head a
touch off-true (his patches grey too). The abominations stay procedurally wrong on purpose —
nothing in the deep should have a silhouette this honest.

**People are people-sized now.** Every human figure renders at two-thirds
tile scale — one tile wide, a little over a tile tall — so a person stands
*shorter than a doorway* and in honest proportion with barrels, stalls and
lampposts, the way CE1's own travelers do against its doors. The cells
still land on exact 3-backing-pixel pitch, so the smaller sprites are as
crisp as the large ones ever were (combat figures keep their hand-tuned
full-size anchors). And **firelight is earned by attention**: a figure wears
a fire's warm rim only if it stands within a couple of paces *and* faces the
flames — fire idlers turn to the coals they keep — while anyone turned away
has the late fire-glow washed back off them, pixel-exactly, leaving every
lamp's light untouched.

**The streets are inhabited.** Lamp posts stand **beside the roadways** —
never on the cobbles, never on a cooking fire's or a
stall's tile. Braziers gather **idle folk**: shiftless regulars warm their
hands at the fires, shuffling a step now and then, and they'll talk if you
walk over. **Barrels, crates and stacked crates** lean against the walls
where freight waits — by the Grave-Market, the Pawnbroker, the freight
corners. And the question *where do they get food* is answered on the
cobbles' edge: two **meal carts** (one off the plaza — MEAL CART, one near
the Grain Yard — KETTLE STALL) sell a hot meal for 3g under striped awnings,
kettles steaming, sausages hanging. Walk up and tap one to buy — a hot meal
eats back +25 stamina; a light-fingered sort (AGI 10) may try the vendor's
pocket-slip instead and rarely gets away with it. Laundry lines over the
tenements sway **lazy**, not electric. Every building is **solid ground
to its last tile** — the gatehouse's oaken doors are shut, the training
yard is walled ground — you use a building from beside it, never from
inside its footprint (touch: tap the building, you walk up and it opens;
Z/Enter/Space at its side opens it on keyboard).

**The buildings are rebuilt Curious-Expedition-style too.** Every house in
Jericho now stands on a **dark stone footing** (coursed, seam-lined) under
**warm roughcast walls** — each building its own earthen wash, faintly
mottled like aged plaster — with **timber corner posts and a head beam** in
near-black oak. Above, a **pitched tiled roof overhangs the walls on every
side**: alternating tile shades in the building's roof colour, course seams
every few rows, a ridge highlight, and a shadow line tucked under the eave.
Out of the roof rises a **brick chimney** — dark brick body with a shaded
face, brick stipple, a broad cap — and hearth smoke climbs from its top in
slow puffs. Doors are **banded oak**: lintel beam, recessed
reveal, plank-seamed leaf, two iron bands and a gold handle, in the same
tile position as always — and doorways are **proper doorways now**, taller
than the people who use them (the lintel and leaf widened and raised;
where a window would have hung over the door, the wall stays bare for the
plaque). Windows gained **pale sills and a single upright mullion** — two
narrow panes, no bar crossing them.
Every trade hangs an **honest sign**: the tavern a bracket with a swinging
lantern that glows at night, the guild a purple heraldic banner from the
eave, the clinic a bleeding bowl catching a red drop on a hanging board, the
office a paper
notice, the work-shops painted boards showing the trade itself — washtub,
bone-and-knife, candle, stacked coins. The Flayed Lamp and the
Grave-Market no longer keep a doorman loitering outside — the doorways read
cleaner for it — and in the doormen's places, **nailed to the wall over the
door, a small dark plaque with a gold frame and two gold nails** bears the
trade in miniature: the tavern's lamp (flayed of any shade) for the Flayed
Lamp, the weighing scales for the Grave-Market, where everything you bring
up gets weighed anyway. The **law of the round: nothing is
drawn on a building that does not depict a real object.** The old draw
layer's artifacts — a floating smoke box over every roof corner, plank
seams running through stone walls, purple bars hanging in mid-air, a black
plaque nailed to nothing, a cross without a sign — are purged. And the
**rooflines are lawful ground now**: nothing stands on a building's roof —
no freight crate, no cooking fire, no loitering idler (the door-picker no
longer offers the roof side to fires or walkers, and the freight stream is
filtered off every roof-edge tile after seeding, so every crate that ever
stood legally stands exactly where it stood — only the thirty-nine that
used to perch on the roofs are gone). **No letters hang above the buildings
any more** — the name-plates, plaques and trade signs say the trade; the
sky says nothing.

**The delves wear the same law.** The seven landlords are **bodies now**,
not glyphs nailed to a tile: each of the seven lineages has its own
sprite (the Gnawing Chancel a mass of bone and jaws, the Sow of Small
Deaths a wide grey-rose hide trailing veil ribbons, the Hunger With a
Clock in It red meat around a gold dial whose hand really turns, the
Marrow Auditor tall white ribs over black eyes, the Cartographer of Veins
vellum gridded with red veins, the Drowsing Host a mound of folded
checking hands, the Lamp-Bearer a tall bowed sooty figure with faint gold
eyes), it **walks its own room** while you are on the floor - caged to
the room, off the walls, off you - and it **comes to meet you**, closing
the last pace to open the conversation itself. A fight you flee leaves
the landlord standing where it stood; only a landlord killed stays dead.
And the rooms keep **torches that start dark**: one beside an exit of
every room (never the middle of the floor), unlit and cold until you
step on one and choose to light it - decline once and the floor stops
asking. A lit torch burns with a small flicker and a warm glow by its
door, and marks the room **gold on your map**: a way of keeping track of
where you have already been, paid for in matches rather than in fog.

**Touching a building is using it.** Walk into a door and the door
answers: bumping any wall of a building with keyboard, controller d-pad or
finger-steer opens the same facility a tap would — the hero turns to face
the door as they touch it, stands where they stood, and the menu comes up.
The home keeps its door law (it answers only within a stride of its own
doorstep; the far wall stays a wall), the Gate of Openings opens to the
bump, and a held key against an open menu never double-fires.

**There is no Jesus here, and now the walls know it.** Every cross in the
city's draw layer is gone: the little bar-through-upright in every window
is now a single upright mullion between two narrow panes; the flesh-setter's
bound cross is a **bleeding bowl catching a red drop**; and the Church of
the Holy Gate's rose window no longer carries a pale cross — it holds the
**Choir of Seven Lights**: a center light and six about it, shimmering
gold on dark glass, which is at least a doctrine Jericho's own (the
vanished rose bodily to the Choir of Seven Lights, and the lights are
good). A twin-engine pixel diff (HEAD vs patched, seeded from boot, same
camera stops) proves the only pixels that changed in the whole frame are
exactly those three regions and nothing else.

**The fight opens with its whole mouth.** The combat intro no longer clips
the opening text to four rows of five-plus — its box now grows upward to
fit every wrapped row of the lore and the never-seen line (squeezing to a
tighter 9px pitch when the text runs long), so nothing ever starts
mid-sentence. And the opening lore has moved out of the running fight log
entirely: it lives on the intro screen where it belongs, and the log box
below the foe starts holding only the one-line entrance — fight events
displace it as they happen, never the opening's own first words.

**The ironmonger sells opinions, not just edges.** Every weapon and armor
in the rack now carries a named special, stated on the price board and in
the item's own description:

- **Crude Spear — FIRST STRIKE.** Your opening attack of a fight lands
  before the thing can answer; the reach keeps it at a spear's length.
- **Bone Saw — BLEEDS.** The wound keeps working: -1 HP from the enemy at
  the start of each of its turns.
- **Wardriver Maul — STAGGERS.** A blow (28% chance) rings on after it
  lands; the thing it hit loses its beat — you act twice.
- **Surgeon's Scalpel — PRECISE.** A crowned die reads +4 on the blessed
  edge instead of +2.
- **Widow's Mail — worn UNDER other armor.** A second slot: cinch it
  beneath the plate and **both layers count** (mail 2 + plate 3 = armor 5).
  The bag shows WEARING and UNDER and the armor total.
- **Quilted Jerkin — light on the feet.** Armor 1 and +2 on the run for it.
- **Wall-Sergeant's Harness — heavy.** Armor 4, but -1 on the run for it.

And those run bonuses are real arithmetic now: fleeing rolls
**d10 + agi + your kit's run bonus against 9** — the jerkin has talked
more than one diver out of a grave, and the harness has weighed more than
one into one. The combat log says which kit you were wearing when the dice
read your weight shift.
- **Yes-Plate — refuses one death.** Armor 3; once a fight, a blow that
  would drop you holds you at 1 HP instead. It has never said no.

The deep, meanwhile, has learned to watch you. Two new habits ride the
same old law of dodge and block:

- **Feintblade — PUNISH.** A thin blade (dmg 4, 95g) that was never
  guarding, only waiting: every blow you slip entirely arms it, and your
  next landed strike carries the answer it owed (+3).
- **Bristlecorse — BRISTLES.** Boiled hide set with quarry spikes (armor
  2, 85g): a blow you turn aside entirely leans on the points, and the
  points do not care whose weight it is (−2 to the thing that pressed).

And the creatures study you back. Tier-2 horrors have learned to **lean
their weight through a full guard** — the block holds, and 1–2 damage
comes through anyway, into you; a guard held at 1 HP is a place you can
die behind your own shield. Tier-3 horrors, and every landlord on the
milestone floors, also **read the slip**: evade or parry a reader's blow
and its next swing comes already loaded for exactly that miss (+3, and
the log says so). Tier-1 creatures are still only weather. The habits
stack with everything else a landlord carries — the Queue's line, the
warden's wound-scent, all of it — because down here, being predictable
is just another way of paying.

The Iron Shard and the Balanced Hand Axe stay honest, opinionless iron.

**Nothing you are meant to read can leave the screen.** Every
free-floating number and verdict clamps by its own measured width, the
combat log wraps a character tighter off its right edge, the wounds,
fevers and mind-wounds in the HUD shrink to fit instead of running off
into the dark, and the hint line at the top of the screen wraps to three
rows instead of silently dropping its third. The stat-check die — the
one the thief's fingers and the liar's Wits swing on — now catches on a
tap anywhere, the same law the combat dice always kept: space, Z, or
mouse. And people introduce themselves now: stand beside anyone who
waits on a floor — a landlord, a member of the Queue, the Gatekeeper,
the King's Remaining, a Husk — and their description starts at the top
of the screen, once per approach, non-blocking, in the same dry voice
the bestiary keeps. The floor's own introductions (the Queue's warning,
the meetings, the stalks) still speak first.
Old saves keep their gear: properties attach by name on load, and a spear
carried for weeks suddenly keeps the reach it always promised.

**The body learns by doing.** Every stat check attempted, every swing, every
guard set and every run for the exit is a *use* — Jericho keeps the ledger of
which of your four stats you have been leaning on. Defeat a monster, or force
your way through rubble, spikes, foul air, a pressure plate or a chasm, and
there is a **1-in-10 chance the dark pays a life back along that line**: the
stat you have used the most grows by one, named in the text ("Wits grows")
and stamped on the screen. Brawlers thicken; trap-readers sharpen; the ones
who keep their nerve against the foul air find more of it. Old saves wake
with an empty ledger and start their own.

**The new law of the body.** This is a new version of the game: old saves
are deleted on boot, and every body is born at **1** in Strength, Agility,
Wits and Will. A stat check is your **stat + one die you stop yourself** —
a single visible d6 tumbles and the face showing when you catch it is the
roll; wounds and ills weigh the stat down before the die ever spins. The
tariff graduates by band of five floors: fair at stat 1 on floors 1–5,
hard to make with stat 1 on 6–10, mathematically impossible at stat 1 from
11 down (the best a stat-1 hand can throw is 7). The deep therefore demands
a grown body — the 1-in-10 growth that rides inside every kill and cleared
obstacle is the ladder. Town checks keep a flat tariff; the die you catch
is the die that decides, stamped gold PASS or dull red FAIL beside the need.
The die reads at its own pace, and Wits sets it: 0.3s a face for a newborn
body, and 0.01s slower a face for every point of Wits — a studied mind reads
a trap calmly while the unlettered eye races it. Combat dice keep the same
kind of law with Agility: the difference between your Agility and the
creature's sets the pace, and 0.3s a face is the hard floor.

**Every doorway has its worn path.** Each building's doorway is carved once
when the town is built: the front-row tile nearest the cobbles, ties falling
to the middle of the wall — only the south-edge sheds, with no front on the
map, hang their door on the side tile nearest the walk. From every doorstep
a path of packed earth runs back to the nearest road, the shortest open walk
the ground allows, and it stays worn: no trash, no crate, no lamp post, no
cooking fire stands on it, and no fire squats on a doorstep — the fires
stand beside the door, on dry ground when the ground offers any.

**The dead carry what they loved.** Every kill holds something for you,
guaranteed — and gold is human now. The creatures of the deep were people
once, and what they drop is what they kept: each band of five floors has
its own theme, so the first band's things carry a child's stitched teddy,
a one-eyed doll, a whittled wooden horse, while the ossuary band sheds
gold dust and gilt teeth, the church band its worn crucifixes and
waterlogged psalm books, the brides' band the thin wedding ring and wire
flowers that cannot wilt. A weak thing carries a small keepsake and a
great one carries a treasure (the value rides on its strength and your
depth), and strong things sometimes carry two. Humans — bandits,
duelists, toll-takers — keep their purses and still pay coin. Loose loot
on the floor itself is now rare near the surface (about 1 room in 25) and
grows likelier the deeper you descend, until by the nineties nearly half
the floors hold something somebody dropped running. And in the Ossuary's
band kneels a landlord made of money: **The Gilt Colossus** is plated in
every coin the dead were ever paid, and it is not wearing the gold — it
is MADE of it. Every cut takes a flake of its body for you on the spot,
and killing it pays like cracking a treasury.

**The living have limits.** The people you meet Below — fellow delvers,
toll-gangs, duelists — are real folk who live in Jericho, and a person
can only delve as deep as their nerve allows. Every meeting rolls that
person's limit once: the shallows are full of the living, but the bands
thin as you descend — about two meetings in three at floor 16, one in
three at 24, and past the thirty-second floor nothing human at all. The
crown's soldiers, with their mail and discipline and warrants, dare
deeper than drifters, but they thin out too. Meet someone far down and
they say so themselves: nobody stands eighteen floors down by choice.

**A delver's deal is a question, not a law.** When another delver takes
a piece of your loot into the lantern light and names a price, the
price waits for your word: THE OFFER - take the coin or keep the piece -
and a declined offer is declined without complaint; down here
everything keeps. And the news they trade for a shared ration is the
deep's own news now: always about what is actually ahead - the next
milestone landlord on its own floor (all nineteen, from Samsa on the
fifth to the First Refused on the ninety-fifth, each carrying a verse
of its description) and a named horror from the tier you are climbing
into for the walk between, the Opening's own dead included when it
keeps them. Past the ninetieth the rumor says so plainly: no more
landlords, only the floors themselves, and what walks them.

**The milestones keep their own floors.** Every fifth floor has a
landlord, and the first three have names. And every landlord, named or
not, is built to read as the floor's verdict rather than its average
tenant: **a fifth again the flesh, a hand's weight more behind the blow,
and one shade harder to catch** than anything else walking that level —
the floor's other creatures are the weather; the landlord is the storm.
On **floor 5, Samsa** hangs
from the beams on six human arms — a person-sized bug with mandibles and
wings, and its legs are somebody's legs. Three turns it fights on the
ground; then it takes the wing for one turn and no melee weapon can
reach it. It attacks indiscriminately — unless your pack carries a **Wet
Ledger Page**: it will not touch a reader, and it will keep its distance
until you make it otherwise. On **floor 10, the Bruder** — a robe full
of human arms, a moth's face, a toothless human mouth — will speak with
you, and its ask is strange and gentle: **light every torch on the
floor.** But fire is its theology, and it goes both ways: every torch
you light makes its blow land harder if you turn on it, so the quest and
the bounty pull against each other. Fireless, it flees you; burning, it
walks the whole floor to the torch you lit last and circles it like a
kept promise. On **floor 15, the Judge** — a centipede-built court with
a hammer in one hand and level scales in the other — asks you, in the
manner of courts, to *bring them justice*: nothing in the wording says
what. The same floor walks a **blind beast on a set route** that attacks
only what stands in its way. It is slower than you; flee and it pursues
one room, searches the room's middle, strikes only from there, then
finds the exit and returns to its route. Lead it to the Judge's room and
the court is satisfied: it lies down, docile, and from then on the Judge
and the beast fight as a pair — strike either and both answer in the
same round. Kill it, and the court does not lose: the Judge turns on you
with a body six times the size, and at that floor's strength you will
not win that.

On **floor 20, the Marrow Auditor** — a tally standing upright, ribs
like ruled columns — runs the deep's most patient war. It generally
ignores your presence. But a body at **full health is a breach**: each
round it attacks you *and* bills −8 stamina, reading out the regulation
you are in breach of (undeclared units, unlogged heartbeats, descents
without a change request, breathing invoiced retroactively), and each
round it may open pages of documents that make you insane — they gnaw
your health in your own handwriting. Walk in **wounded**, though, and
you are its favorite subject: it is pleased with your development, hands
you **one incentive item per injury** (laminated commendations,
unredeemed vouchers, pre-filled corrective action plans), documents your
change management process as **INCOMPLETE, BUT IN PROGRESS**, and
invites you — firmly — to report back for further quality assurance.
Anything in between, it has already filed, and the pages turn elsewhere.

On **floor 25, the Flayed Choir** — ten flayed figures with their eyes
sewn shut, standing very still in one room and singing. You will hear
them long before you ever see them: the closer you walk, the plainer the
hymn gets, from a far-off part-song that fits no liturgy, to names in
the words, to — two tiles away — the creak of stitching as they sway.
They are **not visible at all unless the torch in their room is lit**.
Light that torch, and the hymn stops mid-note: they were standing around
you the whole time. Ten of them attack, each on its own caught dice —
every one weak, the ten of them the threat — while your steel takes
only **one voice per cut**: small iron ends the hymn one singer at a
time; big iron (dmg 4+, 6+, 8+) takes two, three, four voices a swing;
a twin-sixes verdict cuts a line of them. There is no wound to bleed
and no body to stagger down there — only voices, and the door, far.
Kill them all and the last voice leaves the **Bone-Scored Hymn**
behind — a relic scored on thin slats of bone, one voice to a line, the
last line blank and warm — and reading it line by line gives up a truth
the Church would rather kept singing. And if you carry a **Choirbell
Fragment**, the fight offers you another kind of answer: **ring the
drowned bell against your knee** and one of the ten stops mid-note,
deaf or remembering — it will not reach for you that round. The ring
costs breath (−5 stamina), works once a round, does not spend your
turn, and never kills: silence is a way through the siege, not a
shortcut out of it.

On **floor 30, the Hive of Bodies** — a mass of corpses, vermin and
small skittering things, all of it one shape now, and every head in the
heap turns to you at the same moment. It speaks through all of its
mouths at once, always, kindly, and it only ever asks one thing:
**join.** It is not lying, exactly — it genuinely believes only
together can the fleshsmith be beaten, and it does not stop
negotiating when it starts hitting: mid-blow, every head keeps making
the same offer. Say yes and it asks one more question — **resist, or
do not resist?** Resist and it is a fight, patient and delighted, a
heap of huge HP that keeps talking while it swings. Do not resist, and
the hands close: you are part of the argument now. Either way the heap
is fed, and **it is larger for the next heir** — every person it takes
adds half again its weight, remembered across runs. And it remembers
kindly, too: the ones who walked in smiling leave a gift for whoever
holds the knife next — the heir finds **the Welcoming Hand** on the
step, a cured hand that grips back, wrapped in burlap that is warm,
the tag reading WELCOME. Given once; the owing is spent.

Beat the heap instead — resist, and win — and the argument ends the
way arguments do: in minutes. **The Unanimous Minute** is guaranteed
on the kill — minutes of a meeting that never ended, forty hands of
writing, all the same hand, the only motion ever tabled being *join*,
carried every time, still in session — a relic, priced like the
Bone-Scored Hymn, and it gives up a truth of its own: the kill grants
the **fleshsmith** fragment, the doctrine of the maker of mock-men,
and what actually sews down there. And even the heap's appetite has a
ceiling: every heir it takes makes it half again its weight, but only
ever up to four times what it was born — past six meals it is only
bigger, not new.

On **floor 35, the Fleshsmith** — vast and busy, bent double over an
anvil made of people laid end to end, hammering a workpiece that is
still moving. **Every strike is a scream from the anvil**, and the
anvil answers every blow. It looks up and its whole ruinous face
brightens — the way a workman brightens at a delivery — because it has
been needing new material, and you arrived on your own feet, which is
the kindest way to arrive. There is no menu: the delivery does not
negotiate with the package. It fights like a workday, and **every blow
that lands takes its material** — a limb at a time, entered in its
ledger (a new wound each hit; an already-taken limb is not taken
twice, it is worked worse). Kill it and **the Last Workpiece** comes
off the anvil finished at last, by your winning — small, warm, and
holding its own hand — and it gives up the truth of the material:
nothing on that anvil ever did anything, except be findable.

On **floor 40, the Tree of Echoes** — a tree built of bones, every
branch a fused ribcage, and from the branches hang its fruit on
**umbilical cords**: newborn things, changed, quietly crying. It does
not chase and it does not speak — it has stood in this dark so long
that everything anyone ever said down here has soaked into it, and it
can say it all back. At four steps the bone leaves stir with no wind
and you hear, briefly, voices you have buried; at two, the fruit turn
their heads and cry, and every cry is an echo of somebody's name;
walk all the way in and the tree takes that as consent. It has no
blow of its own worth the name — **it answers with yours**: the last
blow you gave it comes back at you in full, and every child that
cuts loose from its branches (six in all, one per sixth of its
health) falls crying an echo of someone actually gone from your
Jericho — your dead, or the things you unmade — and each falling
child rides the echo down louder. You are, in the end, fighting your
own violence, held by people who never got to have any: hit it
softly and its answer is soft; swing like a verdict and the verdict
comes back, plus the children. Out-argue it and one fruit comes down
whole and unspoiled — **Your Own Voice, Returned** — which says your
words back to you, kindly, the way you did not say them, and gives up
the truth of the echo: the tree is not haunted; the tree is storage.
Carried, it changes what a parry is worth: your riposte answers with
whichever is heavier — your edge, or the blow it just heard, doubled.

On **floor 45, the Home-Seeking Rot** — rotted flesh tall as two
people, holding itself together with both arms like a coat that no
longer fits, and the corridor behind it scratched with tally marks,
thousands deep: it has been counting how far home is. It asks
everything it meets one question — *have you found home?* — and your
answer arms it. **Homeless, it takes pity on you**: the first thing it
has ever met without walls, so it gives you **The Room It Kept**, a
small warm thing it made out of what it had, and its arms remember how
to open for something kind. **Householder, it goes hungry**: tell it
yes and it comes through the doorframe saying *your home is where your
heart is* — moving in through your chest, keeping pieces of your pack
in its rot, mending and calming on every piece it takes (+3 to it,
−1 to its hand) — tell it no, and envy reaches: a heavier hand that
wants nothing of yours and takes only the same two places every time
(ribs, back — where home is kept). Win, and the rot comes apart warm:
everything it kept falls out of it, and your pack stretches to hold
all of it again. It has never once been told yes kindly; yours is the
whole fight.

On **floor 50, the Hermit of the Fiftieth** — a great layered coat by
a fire, waving you over with an arm too broad to be one arm, calling
you *newcomer* to nobody, and making room where there was always a
great deal of room. It is not aggressive; it is worse: it is
hospitable. It rules this floor **together with its crew** — Maret who
kept the guild ledgers, Tolm the lamplighter, Vess the bailiff, Quill
who filed things, Sefa who swept a nave, Brodd who had six children,
Ivet who married one, Oren who drowned quietly, and Nana Cress who
kept a boarding house — and the crew will sit with you, one member per
sitting, and hand across the fire a true piece of every other
landlord's nature (each tale comes with its fragment of the deep's
lore, once). Talked out, they say *come back any time — we are not
going anywhere. We literally are not going anywhere.* And they mean
it literally: when all nine tales are told you may look at them
properly, and the firelight shows what the clothes have been hiding —
old, careful, hand-sewn seams, and at every seam the soft round
shadow of a face. **The crew is not sitting in a circle around the
hermit. The crew is the hermit.** Nine faces in one body, sewn in an
even ring under the clothes, each still talking in its own voice,
each still waiting to be strong enough to walk back to the city. They
did things — that part was true. They cannot return — also true.
There is no hermit to return, and no crew to arrive. The fire
itself is on offer, once per meeting: **rest at the fire** and it
knits a little back into you (+5, never past whole) while the crew
makes room without breaking off. Even in steel the coat is reluctant
(sometimes nine voices simply argue a round away), every swing is
somebody's, and when it falls the coat settles at last and nine faces
close their eyes, one by one, the way a crew turns in for the night.

On **floor 55, the Tax Collector of the Fifty-Fifth** — a fat shape in
a coat of confiscated deeds at a desk, weighing something in a set of
brass scales, and the something on the scales is another set of brass
scales. It has your name already; it has simply spelled it wrong, the
way the deep spells everything it keeps. Everything on every floor is
in arrears, including you, including the dark. **It does not rob — it
assesses.** Its body is coin: every blow you land knocks flakes of
gold off it into your hands, and the levy comes back around every
round, off the top of your purse, assessed without asking — and every
flake you take off its body shortens the account, until it
reassesses your armament upward and hits harder. An empty purse is
taxed in kind. **Passage can be bought**: 40 gold at the desk and a
stamp comes down — the only kind word down here — *PAID*, and the
floor's hungry things know a paid traveler when they see one. Or pay
the duty **mid-swing**, and the fight was never a fight, only an
account, and accounts can be closed. Kill it and the purse bursts:
everything it ever assessed comes out of it at once, and **The
Assessor's Stamp** with it — brass, warm, the only clean page in the
deep's whole ledger.

Sixty floors down waits **the Good Doctor of the Sixtieth**, and it is
kind to you, and that is the worst thing in the deep. It considers you
an animal, and it is not wrong: it will treat your wounds at the desk
— all of them, free, once a run — and it will not let you leave,
because no animals are allowed in the city. In the fight its blows never
harm you: every blow that lands is an **operation** — steel in one
hand, suture in the other — it closes you up (+3) and takes an old
wound clean out of you, and each operation lays in a different kind of
stitch: **you are being KEPT.** At the third stitch the sedation takes
hold (your strikes land −2), and at the sixth there is nothing left to
negotiate: *There. Kept.* — but it does not kill what it keeps. You
wake on the table whole, every wound closed, not a scar out of place —
and it carries you, asleep, five quarters back toward the edge of the
city — up one passage and down the next — because no animals are
allowed in the city, and five quarters out is as close as it will take
you, and puts you out into the dark: *"Run along home," it says, already
turning back for its instruments. "Naughty animal."* It heals itself
easily too — between rounds it pulls a stitch through its own side
without looking, because its body is just another patient. But hurt
it badly — below a third of it — and it looks down at what you have
done and sighs: *"You may need to be put down."* From then there is
no suture in its hand, and its blows come twice as hard. Watch the
instrument cloth in the bestiary: the instruments are laid out in the
order they will be used. Kill it — the only way out is through, and
evasion keeps its sutures off you — and it dies reaching for one more
suture out of habit, and you take **The Discharge Papers**: signed by
the only physician the deep has ever had, signed dying, out of habit,
and they are valid. The first animal ever to leave this floor on its
own feet.

Sixty-five floors in, something keeps the pest-house door. **The
Pest-Warden of the Sixty-Fifth** is not a landlord that talks — it is
a low, gaunt beast that has outlasted the mercy it was hired for, and
it does not hunt the living: **it hunts the opened.** Walk clean and
it will not touch you — you will only ever see it at the edge of your
light, a shape that breaks the dark and holds there, and every time
you press toward it, it gives ground; every time you drift, it closes
a step. It keeps itself just past what you can see, on the verge, the
way its kind has always watched a wound. But bleed — on a trap, on
anything — and the fight you never chose begins: it comes in low and
quiet, it was never going to fight you, only to feed, and a wounded
man smells of dinner (+2 on its blows, and it tells you so, once).
Heal to full mid-fight and you risk talking it out of you entirely —
a whole animal is not food, and four rounds in ten it simply loses
interest and is gone. So the fight is the choice it always was: keep
fighting wounded and take the kill, or heal and lose it. Corner it and
it does not fight — it is simply elsewhere, gone from the edge of the
light, waiting for the next smell. Kill it — quietly, the way it did
everything, at the end of a very long shift — and it leaves **The
Warden's Collar** behind: heavy, buckled, the old good-Warden's
stamp still on the tag. Something in the deep is one employee short.

Seventy floors in, the deep stops pretending to be wild. **The Bone
Mason of the Seventieth** is a floor with no fight in it at all: the
whole quarter is a house built of bone, walls and furniture and all,
and the house itself is the boss — a skull on a pedestal in a hidden
room, the foreman of a job that was never finished. The corridors are
not carved, they are *built*, and they are still being built: the
doorways are lattices of crossed femurs that breathe open and shut on
a rhythm you can learn (a closed gate caught while you stand in it
keeps what it catches — Strength tears you loose, Agility slips you
out, or you Wait for the house to breathe). All four stats have work
here: Wits finds the fitted wall that hides the skull chamber and
reads each gate's rhythm standing beside it; Will rocks the cradle and
endures the wardrobe's mirror and speaks your name to the skull;
Strength shoulders the slab open and shatters what waits inside;
Agility slips the lattice. The furniture is bone and the children's
things in it — the teddy, the wooden horse, the doll — are real, and
the traps come four to a floor on top of the usual toll. Speak your
name at the skull and you are registered as a guest: every gate
learns its manners for you and the seam shows on your map, blinking.
Or **shatter the skull** — and the floor becomes stagnant: the gates
stand open forever, the traps lie where they fell, the house stops
breathing, and the Mason's Trowel is yours, along with the truth: the
corridors are built, not carved, and the mason is the finish.

Seventy-five floors in, the deep keeps a priest. **The Confessor of
the Seventy-Fifth** hangs upside down in its own net across a chapel
the house stopped using — eight legs where the cassock splits, a face
that still remembers how to be kind, and mandibles it keeps trying to
fold into a praying position. It is part mad, part entirely right,
and it has questions: kneel into the net and answer its catechism
about the religion — honestly, in your own words, not the Church's
copy — and the net lets you out by the door, richer by one true thing
per answer. Answer wrong — even once — and the net is for keeping: the
fight begins, and in it the priest is still partly a priest. Some
rounds it spins silk over your sword-arm (tear free with Agility or
lose the round), and some rounds it says the holy words at you — and
the holy words take payment in meaning. The deep has always wounded
the body; now it wounds the mind: **wounds of the mind** are real
wounds, they weigh on every check exactly like a wound of flesh or a
fever, they are named on your sheet beside the rest, and they do not
heal by walking — but the Church of the Holy Gate will hear them out,
for gold, the way it buries the dead: you stand up lighter, the words
still true, and just yours again. Kill it and the cassock empties
mid-question, leaving **A Sallow Symbol**; answer everything right
and it gives you **The Hymn, Corrected** — sung right, it quiets them;
sung right, it also answers. Do not sing it at the Gate.

And the wounds themselves have stopped being a number in a ledger —
**the body's damage shows in the picture, and the mind's damage shows in
what the picture contains.** The wounds are split now: a maimed leg or
knee leans on Agility and negotiates every step — some steps the leg
loses outright, and the auto-walk paces itself slower to match; an arm
or hand leans on Strength; ribs and back lean on Strength; and a
damaged **eye** is a thing you see through: the world comes back
doubled at the edges, soft smears drift across it and will not resolve,
and every so often — on a clock with no randomness in it — **the eye
goes out for a blink**, and you walk a half-second in the uninterrupted
dark. Two bad eyes are worse and more often. The mind's wounds do not
touch the body's dice; they touch what the world contains. A wounded
mind manifests: a creature standing at the edge of the light that is
gone when you look; **people who do not exist**, meeting you in
corridors, wearing your mother's coat; **panic** — the heart going like
a fist on a door, a red tide rising in time with it; **paranoia** —
whispers along the bottom of the glass about something that has matched
its pace to yours. The more wounds the mind carries, the more often the
world does this. It is all deterministic — the deep does not need
Math.random to haunt you — and none of it can hurt you. That is not
the same as harmless.

Floor eighty keeps **the Long Mother of the Eightieth** — a woman grown
wrong, rows of teats, and at each one a husk of a child, feeding on what
her body makes for it instead of milk — and she is the rarest thing in
the deep: a landlord who does not want anything from you. The quarter is
warm, which is the first wrong thing, and the whole family ignores you —
wanders, feeds, hums its one wrong lullaby if you stand beside it — and
you can walk the whole floor, in and out, without ever drawing steel.
The floor has exactly one law, and you already know it, because it is
the oldest one: **kill anything on that floor — creature or person, one
thing — and everything behind the walls stops at once.** The husks drop
from her all at once, like fruit let go; "NONE SHALL HURT MY CHILDREN,"
she says, in a voice that comes out of the walls as much as out of her;
and the whole warm quarter turns toward you — she hunts now, slow and
enormous, and three husks hunt with her, and the husks are worse than
she is, because half the time a husk is not trying to hurt you at all.
It is trying to be picked up. It does not know anything else to ask
for. She presses a husk to her wounds mid-fight and steadies; swung at,
she is a wall leaning. Kill her and the last thing she does is reach
for the nearest husk, and the husk climbs onto her, and feeds — it does
not know any other way to be close to her — and none of the husks hunt
you after, and **The First Swaddle** is yours: still warm, and whatever
it was wrapped in first is still in it, in the way families keep things.

Floor eighty-five keeps **the King's Guard, Remaining** — three of what
the household guard is now, marching in step where no king has marched
for a hundred years — and they are the deep's purest soldiers: mutated
past their own mothers' recognition, mindless, with no questions and no
challenge, because "you are in the king's house and you are not the
king" is the whole of what survived. They patrol in formation, they
advance in step, and they fight the way they were drilled, which is the
problem: **every wound you deal lands in the front guard, and the
wounded one gives ground** — the one behind steps into its place,
shield first, and the wounded one heals in the back rank (+2 a round),
and they rotate as long as there is a rotation. The rotation costs them
the swing — a tactical withdrawal is a round where nobody hits you —
but it also means you are never hitting anyone fresh for long, and the
back rank keeps stitching itself up. **No rotation saves a dead one:**
kill the front guard outright and the formation just closes around the
gap, which is the discipline's one mercy — it does not grieve. Outlast
the rotation and the last one goes down in the stance it was posted in,
leaving **The King's Last Orders**: a sealed warrant, still carried on
duty a hundred years past the end of the duty.
And they are not patrolling at random, either: the farthest room from
the entrance is the throne room, the sentry is posted between the door
and the king, and it holds that post - walks home if a fight drags it
off, shuffles in place otherwise - because on the throne, seated the
way a man sits when the sitting is the duty, is the king: a hundred
years dead, the regalia still on, the eye sockets burnt out, not empty
but scorched from the inside, the way a lamp goes out that looked at
something too bright to survive looking at. Search the body and you get
**The King's Signet** (still warm, and it is not the room that warms
it) - and three sets of boots come to attention somewhere behind you,
because the formation converges on a thief, in step, from anywhere on
the floor. You can also kneel, and be counted; nothing was ever going
to answer, but the posture is correct.

Floor ninety keeps **the Frozen Queen of the Ninetieth** - and she is
not what she was: a golem in human flesh, limbs frozen shut to the
body, seams of frost drawn where her joints used to bend, every part
of her welded to every other part by a hundred years of cold. She is
static - she stands directly in front of the way down, and the stair
refuses to work while she stands there - and **no regular attack does
anything to her**: steel lands, and rings, and leaves a bright scratch
that is already closing; even twin sixes only star the shell, and the
shell knits. **Only a special attack - the whole weight of the body
put into the blow - cracks her**, and every landed special opens a
seam the next one goes in deeper through (+1 damage per seam, and it
rides a crit). Her cold is part of the fight too: every blow of hers
that lands takes 2 stamina with it, and it stays in you. Kill her and
she comes apart along the seams like a lake letting go of a winter,
leaving **The Queen's Wedding Band** (gold, a vow, a hundred years of
ice - the vow is the part that did not thaw) and the truth: she went
down after the king, alone, and found what he looked at, and the deep
kept her - facing the way down, the way a sentry faces out. Nothing
has told her he is gone, and nothing will.

Floor ninety-five keeps **the Endless Queue** - and the way down is not
guarded so much as it is OCCUPIED: the stair is the front of a queue a
hundred years long, grotesque patient caricatures of people waiting for
the doors to open and let them in, begging politely, all of them at
once, the way rain begs. The line winds back through the rooms of the
quarter (shoulders apart - a queue, not a crowd), it creeps forward one
greedy step at a time, and it does not look kindly at anybody who tries
to skip it: being AHEAD of someone in the line is skipping, and the
first cut is warned ("There IS a queue"), and the second cut brings one
of the Queue out of the line at you. At the front stands **the First
Refused** - the only one of them who remembers the door OPENING - and
they will not let you pass for gold or blood alone: **tell them a truth
the city forgot** (spend one of your lore fragments) and for the first
time in a hundred years the front of the queue moves; **cut past them**
and fight the First (who is held up by the line behind them - +3 every
round - unless you have taken a number, because a number-holder who
cuts anyway stands ALONE, and the line knows it); or **take a number,
and wait** (number 8,347; it costs a week and 4 stamina, but a counted
traveler may walk the line unmolested - it checks your number and
shuffles half a step aside). The stair refuses to work while the front
of the line stands. The First's death pays **The First Number** (value
95 - the first number ever taken at the door that never opened, called
by nobody, still being waited on) and the truth: nobody was ever
refused - refusing is a door's answer, and the door has never answered;
waiting is not the toll. Waiting is the meal.

The hundredth is not a floor. It is **one huge room, and in the middle
of it stands the Gate** - and before the Gate, ordinary as a clerk,
stands **the Gatekeeper**: a regular person, sandals worn through,
compelled by the gods to do the *lüftung* - once every hundred years
the gate is opened and the divine is released into the world - a chore
the binding outlived the gods, and the binding's current body cannot
put it down and cannot die. They do not oppose you. They answer what
you ask - the Gate, the gods, the lüftung, themselves - and what they
want is said plainly: the six chants of the truth if you know them,
and if not, they hope you kill them - "either way, finally: a
release." Killing them is a mercy the game pays out in full (their
face relaxes; **A Half-Written Letter Home**, value 100, and the
keeper's truth come out of the coat). **The Gate opens to the six
chants of the truth** - the six lore fragments - and when it opens,
the checks happen for your ending: the three great deaths, the ninth
depth, the five paid graves, the child who outlives you. Every term
met, the door stands open all the way and the duty is offered; gaps,
and it stands open a hand's width - enough to see the hall on the far
side, not enough for the divine, not enough for you. The chants can be
sung again. (And if your own heir holds the door when you arrive ready
- the old claim still stops you at the stair.)

## The loop

1. **The city (your base).** Jericho's drizzly streets hold the facilities:
   - **Guild Hall** — rumors of what waits below (5g), the Wall of Names.
   - **Grave-Market** — sell your loot, buy rations/bandages/rope/antitoxin,
     and the ironmonger's rack: Surgeon's Scalpel, Iron Shard, Crude Spear,
     Bone Saw, Balanced Hand Axe, Wardriver Maul (dmg 3→8), plus Widow's
     Mail and Yes-Plate. Money only comes from what you drag out of the
     Openings.
   - **Flesh-Setter** — pay to have wounds sewn shut.
   - **The Flayed Lamp** (tavern) — hot meals, rumors, and 6 NPCs
     you can court life-sim style: talk, gift, declare intent,
     marry (needs a Bone Ring, affection, and *a house*). None of them
     are here by choice: debts, notes held by the Kindly Fellows, a
     charge ordered at the bread riot, ash-field exile, one lamp still
     lit for a husband eleven months gone. Each tells her own story
     when you talk.
     **"Who is here tonight? (court here)"** shows the whole room: ages,
     who is wed to whom, who died — and picking anyone tells you their
     story and, if they are unattached, lets you **Begin courting** them
     on the spot.
   - **Housing Office** — buy the Leaning Tenement (500g), then upgrade it:
     leakproofing, warm hearth, nursery, reinforced door — and then
     **build rooms**. Each room costs **500 + everything before it** (first
     room 500g, then 1000g, 1500g…), and each is built and walks the
     floor as furniture: the **Kitchen** fattens the pantry (+60, once
     per delve), the **Bedchamber** teaches sleep to hurry (3 days
     instead of 7), the **Washroom** draws one bath per delve that
     sweats out a sickness and sends you out scrubbed — **prettiness
     counts, in courtship** (+2 affection while the rosewater lasts).
     The **Gymnasium** (Strength or Agility) and the **Study** (Wits)
     and the **Corner Shrine** (Will) each sell a chance at a stat for
     50 stamina; the house keeps its own hours and does not always pay.
     The **Cellar** doubles storage and puts crates and barrels
     downstairs — and **one of those barrels was never in any
     inventory**. Heave the right one aside and a stair opens to the
     **Barrow Cellars**, an undead opening under your own house, chalked
     into the Gate's map from then on.
     **Your house is its own small map already**: step through the door
     and you are standing in a crooked room with a **bed** and a
     **small chest** under the floorboards, a pantry shelf, a lamp-stand,
     and corners that stay swept until you build the reasons to fill
     them. Walk to the bed and press to sleep (three days or seven);
     the chest opens storage (36 slots with the Cellar) — the place
     where a career, not a shopping trip, gets parked between delves.
   - **Grave-Market: packs.** Carry **10** items; buy a **Satchel (35g,
     +3)** or **Expedition pack (90g, +6)** up to 19. Items stack, slots
     don't; the Cellar room widens the chest instead.
   - **The Kindly Fellows.** Not on any street you'll find them on; they find you. Go to buy something and come up short, and outside the door waits a patient man: **100 gold now, 300 when you climb back out** of the Openings - collection day is the day you surface. He can be refused; he keeps the face. When the thugs wait by the Gate, you pay the 300, or **talk your way into paying later (Wits)** - succeed and you get exactly one more dive; fail and the fee for waiting is a **beatdown for 10% of your max HP and 20% of your purse**, and they ask again, right there, and every delve after, until the book closes. A frail body can genuinely die of debt. The debt rides your HUD until it is paid.
   - **Honest work, if you want it badly enough.** The Washhouse, the
     Bone Carver, the Tallowworks and the Pawnbroker will take a shift
     off you - two weeks and 35 stamina (more than the Yard ever asks)
     for a wage counted in single coins (2-6g), with maybe a one-in-
     seven chance the work itself teaches your body something (Agility
     at the wringing, Wits on the appraisal bench, Will in the vats,
     Strength portering the Market's freight). Honest work pays worse
     than the dark and teaches slower than the Yard. But it is sure,
     and sure is never cheap. Too tired to hold a mop? The option does
     not exist that day.
   - **Church of the Holy Gate** — pray for free (sincerity optional; results
     vary by Will), light a candle for the dead (+2 HP), renew vows —
     and **pay for funerals**. When city-folk die the news says who
     wasn't buried; thirty gold at the Church closes their graves and
     heals a wound of your own, or hardens you (+1 Will).
   - **The Salt Bunks** — the houseless sleep here, and the quote is honest:
     **a chair by the stove (5g, +40 stamina)**, or **a salt-crusted bunk
     (12g, stamina back to full and +6 HP)**. Borax in the ticking; no names
     asked at the door. Deck-hand Sal takes the coin and you owe nobody come
     morning. Come up short and you will meet the patient man instead.
   - **Training Yard** — pay sweat and stamina to grind STR/AGI/WIT/WLL.
   - **Gate of Openings** — choose which crack in the world to crawl into.

   **Every place is somebody's job.** Eleven facilities have a keeper
   who is always there: Master Pell the guild clerk, Weigh-mistress
   Corrin, Setter Mala, Barkeep Odo, Clerk Ivvan, the Sexton, Yard-
   master Grett, Laundress Suki, Carver Nol, Old Wick, Broker Feen and
   Deck-hand Sal.
   They know you the way the street does — first visits you are furniture,
   then a nod, eventually your name, and the day comes when "***your
   title*** first," is the whole conversation. Regulars get trusted:
   from the sixth visit on, a keeper may share what their counter hears
   — and a counter in Jericho hears the kingdom's business. (The clinic
   hears nothing but screaming; Mola keeps none of it.)

2. **The Openings (dungeons).** Three gates (danger tiers I–III), each with
   procedurally generated floors: random rooms and corridors, descending
   stairs forever (`>`), an exit back to the city (`<` at depth 1). Floors
   seeded per dive; deeper floors push the danger tier. No time limits —
   but stamina bleeds away every step, and at zero your HP follows. Below
   zero the body starts **lending you meat**: it collects as you go - an
   **injury or an illness for every stretch of the loan** (both spend your
   checks; the flesh-setter will sweat a fever out for 10g, a home rest
   breaks them, the HUD goes red and lists you as *unwell*). **-25 is the
   end of the body's credit**: past that line **every further step is a
   death roll** at the body's table. No time limits - the body keeps
   count instead, and rations and hot meals climb you back out of debt.
   For people with reasons, the flesh-setter now bottles sleep itself:
   **Traveller's Bloodrest**, 35g, wholeness in one swallow — full HP,
   drunk in the dark, even mid-fight, when you have no business
   surviving but intend to anyway.

3. **Encounters.** On first entering rooms, and at placed sites:
   - **Abominations** — 12 horrors across 3 tiers (Grinworm Clusters to
     The Long Mother). Every monster is drawn by a seeded body-horror
     generator: wobbling flesh silhouettes, random eyes/mouths/tendrils,
     bone crowns. Each looks different, every dive.
     Traits: `grasp` (holds you), `swarm` (many small bites), `weep`
     (drains a stat).
   - **Other adventurers** — some share rations and pay over the odds for
     loot; toll-gangs demand 30%; duelists offer winner-takes-the-kit.
   - **Obstacles** — rubble and foul air gather in the rooms; the corridors
     hold the traps: grown spike floors, bottomless chasms, and thin seams
     of pale dust hiding weighed plates (read them with Wits, or a Rope &
     Hook solves most things a stat check won't). Traps are only ever laid
     on **single-file corridor chokepoints** — where the generator can prove
     sealing the tile cuts the tunnel in two, it prefers those crossings — so
     the check is a toll you pay to move, not a decoration. And a chasm is
     also a door: **climb down into it** (Rope & Hook) or drop (Agility) and
     you reach the floor below — depth is the gain, the fall is the price.
   - **Traps stay armed until you truly deal with them.** Back off and the
     seam is behind you, not spent; come back and it wakes again — a failed
     attempt buys blood, not passage. The spike beds and the plates are
     *mechanisms*, and mechanisms keep their maintenance: **a release lever
     waits in every one of them** — on the spikes you *find* it (Wits), on
     the plates you *pry it over* (Strength) — and that crossing is yours
     forever, the teeth sink into the floor for good, and the defused tile
     draws plain stone instead of its glyph. Rope & Hook and Antitoxin spend
     just as permanently, and a clean stat roll opens the way outright. The
     chasm alone never closes: it is a hole in the world, not a gadget,
     though its own drop answers to Strength now, not Agility twice.
     - **No event ever asks the same stat twice**: every menu's options aim
       at different measures of you, so a lopsided keeper has a real choice
       wherever a balanced one does.
   - **Thresholds.** Where a room opens into a tunnel, the doorway is
     drawn as a pale worn-steel line, distinct from the gold room outline,
     so the way on is always legible.
   - **The floor's landlord.** Every floor has its own **miniboss** keeping
     one of the rooms, marked by a violet aura you can see before you step
     in. Some of them (the Gnawing Chancel, the Sow of Small Deaths, the
     Hunger With a Clock in It) are simply **bloodthirsty beasts** — strong,
     honest, and about as negotiable as gravity. But the deep also grows
     **persons**, and their minds work along different walls: to the Marrow
     Auditor, death is just an audit that finally balances; to the Drowsing
     Host, sleep is wealth and you are rich beyond blame; the Cartographer
     of Veins is certain humans are herd animals that come down here to
     scab; the Lamp-Bearer worships your lantern outright. None of them
     is helpful on sight: each **respects a different thing before it
     will receive you at all** (the Auditor hears accounted coin; the
     Cartographer those whose passing has stained its world in four
     places; the Drowsing Host only the nearly-stopped; the Lamp-Bearer
     an offering set beside the flame). Push an unearned conversation
     and the odds are the meeting becomes a bout. Once received, a Wits
     or Will check opens their world a crack, and a success can hand
     you a **truth fragment** the surface churches have never had.
     They **trade** (wet ledgers, hide-maps, bells and rations all have
     buyers below), assign **errands** (deliver a relic, or put down two
     small deaths and tell your host how it sounded), and if you honor an
     errand you gain a **pact**: your names go in their book, and every
     landlord of that lineage will meet you as a friend instead of a fight,
     forever. Fail a conversation with an unforgiving one and the audience
     becomes a bout.
   - **Corpses of delvers** (loot them, or bury them — one of them stands up)
     and old shrines that ask nothing and offer plenty.

   Each Opening has its own light: the Cessgate swims sewer-green, the
   Ossuary breathes dry gold, the Cathedral stains everything violet —
   and each one **hums its own buried pitch** while you're inside.
   Bones, rubble, cracks and wet patches mark the floors; loot and
   shrines pulse faintly, and glint harder the closer you stand when
   your ears are already ringing; dust drifts, water drips, your lamp flickers
   as you move. Robbery works both ways — walk the streets rich and
   other adventurers will look at you like arithmetic.

   **Greedy hands.** The dark owns a lender's patience. It plants
   **glints** in the rubble (Jericho-purple, tempting) that are honest
   double-loot more often than not — and *waiting* the rest of the
   time. It leaves **whimpers**: starved delvers who beg for a ration
   you can spare or can't. Feed one and half the Lamp might raise a
   cup to you; keep walking and the sound follows exactly one corridor.
   Finish it humanely, and it costs exactly one Will. And at the
   stairs, if rooms are still unemptied, the dark leans close and
   recites the gambler's whole liturgy: *one more room, one more
   room* — and if you refuse, it lets you out while the out is still
   open: you climb back to Jericho right then and there. Depth is the
   money: everything the dark gives is worth more the further down it
   gave it (+15% value and roughly a pile more per three floors), the
   kill-drops included. Greed is a stat here; it just reads as stamina.
   And the deep keeps its aristocracy: the three great horrors — the
   Hundred-Handed Host, the Wound-Warden of the Deep Ward, the Long
   Mother — are never met above the fourth depth, and below it they come
   looking for you more and more frankly the deeper you climb. Kill
   them there, or don't write home.

4. **Combat.** Turn-based: Strike, Special (if your weapon carries one),
   Bandage/Ration, Flee (AGI check). Wounds are applied when you're badly
   hurt and each one penalizes every skill check until a flesh-setter (or
   a devoted spouse) deals with it. Kills land hard: the room dims, the
   world holds a beat — **IT STOPS.** — and crit kills come apart in gold.

   **The dice.** Your attack rolls two live d6 on screen — die 1 is your
   **Agility to-hit** against the creature's roll made **behind the screen**
   (its agility + a die you never see); die 2 is **damage**: Strength +
   weapon + the caught die. **Twin sixes = crit** — double damage. When the
   creature brings it to you, its to-hit and its blow are rolled unseen;
   your two dice are die 1 **block** (turns damage aside by Agility + armor
   + the die — a big enough block turns it ALL aside) and die 2 **evade**
   (Agility + die over its unseen roll = untouched). **Twin sixes on
   defense = PARRY** — the thing cannot swing next turn. Guard is gone:
   you defend with the dice in your hand now.

   **The pace.** The difference between your Agility and the creature's
   sets how fast the faces turn: 0.3s a face is the hard floor, and every
   point of Agility you hold over the thing slows the faces by 0.01s — a
   slow creature gives you time to read; a fast one gives you the floor.
   Below a quarter of your HP the **Last Stand** kicks in and every die
   crawls at half pace again.

   **Specials.** Some weapons carry a special attack that raises damage or
   to-hit and pays for it in flesh: the Tanner's Gouge (+2 to hit, −2 HP)
   and the Wardriver Maul's Overhead (+3 damage, −3 stamina) are bought at
   the ironmonger; the Choir Cleaver's Requiem (+4 damage, −3 HP) and the
   Bride's Bodkin's Vow (+3 to hit, and the grip shreds your armor's hold
   for the fight) are found only in the deep. The price is paid whether or
   not the blow lands.

   **Sound & fury.** The game hums with procedural square-wave grit:
   dice tick while they spin, a **chime when you catch a six**, a sting
   for crits, thuds for hits, blood-flash on wounds, coin-jingle on
   payout, and **your own heartbeat leading every fight** (a lub-dub layered
   into octaves, so even a phone speaker hears it) — then, when the fight is
   won, the deceleration is the sound of standing down: each settling beat
   slower and softer than the last. Crits throw gold sparks
   and **punch the screen** — the whole world lurches and swells around
   the blow. Every flash, shake, and shout can be silenced with the
   SND chip.

   **Combat has a tempo.** The moment a fight starts, a fast square-bass
   ostinato kicks in with sawtooth stabs climbing a four-note run — and
   when you drop below a quarter of your vitals it doubles speed and
   drops an octave, because your own blood now has a drum section.

   **The openings have voices too.** Each gate sounds like itself: the
   Cessgate drones a low sewer-note at 55Hz, the Ossuary hums a dry
   tone that belongs to old bone, the Cathedral under the roots
   breathes a near-subsonic cathedral pitch — detuned saws and sines,
   wobbling slowly through a lowpass, fading in as you arrive and away
   when you climb out. Back in Jericho the street-ambience is a soft
   looped rain hiss under the lamp haze. New things in the dark get a
   **cinematic entrance**: screen darkens, the thing drawn large and
   twice its fight size, its lore written across the dark — *- SOMETHING
   NEW -* — until you tap to steel yourself. Repeat meetings skip it.

   People have small music as well: every named NPC has a three-note
   voice motif hashed out of their name, so Sera always sounds a little
   different from Mila when they speak. Sell loot at the market and
   the broker's coins **cascade** out one by one — worthier hauls ring
   longer, relics spark out violet with their banner. Training arcs
   bright when a stat rises and lands flat and sour when the week
   buys nothing. Weddings toll the Holy Gate bell three times; funerals
   twice; and when you die, three long tolls walk you under.

   **After the fight:** killed foes are carved into your bestiary — first
   meetings show only a description and "vitals unknown"; survive a kill
   and you know the thing forever (or learn Deep Reading at the Yard).
   Consecutive crit-kills build a streak that pays bonus gold. Loot is
   graded COMMON / PRIZED / RARE / RELIC the moment it leaves the dark,
   and relics earn a banner.

5. **Reputation.** The city names what you do. Seven kills of one kind of
   thing and you are its **Slayer**; marry and you are **Wed Under the
   Lamp**; a child makes you **Father**; coin makes you *the Gilded*,
   depth makes you *the Deep-Drowned*, three crit-kills in a row —
   **Sixtongue**, three tavern wins — **Spitefinger**. The Guild clerk
   greets you by your latest name; your titles ride your HUD and your
   gravestone.

6. **The Training Yard** drills stats, and — if the numbers are there —
   masters sell **maneuvers**: Riposte (after a parry, your next Strike
   answers twice as hard), Gravedigger's Cleave (criticals dig to ×3),
   Ashen Stare (the weepers can't drink you), Deep Reading (vitals on
   sight), **Parry Eternal** (a parry also settles your breath — +2
   stamina — and steadies your next strike, +2 to hit, AGI 8),
   **Martyr's Calm** (once the Last Stand begins, the slow dice never
   speed up again, WLL 8) and **The Beheader's Hour** (twin sixes against
   a foe below a quarter of its vitals end it outright — a STR 9
   character can behead things that out-stat them four to one).

   **Skill beats stat blocks.** Every caught six stacks one **EDGE**
   (max 3) — each point rides the steel as bonus damage, a perfect
   dodge stacks it, and taking a hit bleeds it all away. A careful
   gambler faces down horrors ten times their pay grade; a sloppy one
   dies rich and full of potential.

7. **The Flayed Lamp** serves food, rumor, marriage and now the
   **Bones Game**: catch twin sixes against the house and your stake
   triples. In combat, your last action stays in the menu as a one-tap
   **Repeat**.

8. **Family.** Court one of six NPCs (affection from talk, gifts — the
   true gifts are Bone Rings and Pale Roses), own a house, marry, install
   the nursery, try for a child, name is rolled from the leftovers of
   Jericho's naming customs. Children grow (spark grows when you teach them).
   Resting at home with spouse and hearth heals more.

   **Courtship is a race.** While you dawdle above ground or loot below
   it, weeks pass, and a courting partner can wed someone else — a roper,
   the ferryman, the one holding her debt-notes — and the news reaches
   you late, the way news does. Slow suitors lose. The Rose costs 60g and
   buys four times the speed.

   **The city keeps filling up.** Roughly once a year someone new drifts
   into Jericho with the carts: debtors, the hunted, people out of
   alternatives, people who will not say why. New faces keep the Lamp
   from emptying out — and give grown heirs somebody left to court.

   **NPC life simulation:** Jericho does not pause when you go underground.
   NPCs age week by week; ignore someone and the odds are they wed someone
   else and have children of their own; past ~55 they start dying of age.
   Births, weddings and funerals reach you as news from the surface — at
   the Lamp's door, when you climb out of a delve, and with the morning
   soup after a week's rest. Neglect is a choice, and the city keeps score.

9. **The hidden history.** Nobody in Jericho knows what the Openings are
   — the city stands on something that used to be divine, opened its
   own doors to heaven, found no heaven there, and died of it. The
   Church of the Holy Gate preaches **fragments it does not understand**:
   bones of the first sinners, promised gardens, a parable about
   vigilance. The truth is found **only by delving**: kneel at old
   shrines, search dead men's packs, listen to the wrong stories told
   right in the Lamp, push to the fifth, seventh, and ninth depths,
   kill the great horrors, light the thirteenth candle for no one,
   pay for the city's graves. Each fragment discovered shows, side by
   side, *what the Holy Gate sings* and *what the dark says* — at the Guild
   Hall or the Church. Nine fragments exist. The city will never say
   any of them aloud.

   **The crown arc — fifty years on a clock that does not care who you
   are.** The kingdom's business is anchored to the campaign's first
   week, exactly so that heirs inherit it in progress. **Year 5:** a
   stranger begins attending the old king — physician, say the criers;
   and the king stops dying. **Year 9:** the king weds the stranger in a
   closed ceremony; the archbishop signs, then retires the same week.
   **Year 18:** the great houses stop saying the king's name aloud — they
   say *after* — and buy rope, armor and divers' contracts; the polite
   strangers in the Lamp stop asking what cures age and start asking
   where the stairs open. **Year 25:** the king dies ("the treatments
   worked the whole way down"); the consort signs as regent. **Year 33:**
   soldiers in crown-issue mail quarter in the guild hall — the first
   garrison in Jericho's living memory — and a corporal posts notice at
   the Gate of Openings that dives need a **crown licence** now. That is
   when patrol roped-off squares, deep-duty levies stamped onto your
   collar, and market manifests marked *evidence* start bleeding into
   street life. **Year 45:** the regent dies — a horrible accident, the
   criers say, right on coronation day of the crowned child, who now
   speaks in the regent's cadence and holds a pen the way she did. The
   houses keep their doors barred.

   Below, the pressure has teeth: during the legion era the dark gives up
   **dead soldiers** (their wounds are not shaped like anything from the
   surface, and their orders are worth reading) and patrols of **Crown
   Commandos** stop you in the tunnels for your licence, your manifest,
   and your purse. Kill enough of them — eight is the arithmetic nobody
   in Jericho could have predicted — and word crawls up the stairs: the
   banners come down along the quays, the decree says *redeployment*,
   and Jericho toasts the withdrawal the way you toast weather. No
   speeches. The dark does not sign contracts.

   **The coup — the kingdom eats itself.** Around **year 120**, or just
   eight years after the military waned (whichever comes first), the
   great houses move: the crowned one disappears — not dead, the houses
   insist, merely *transitional* — the crown is never found, and a
   committee of houses rules while the quarrel goes to war. Jericho's
   one road now runs mail shirts out and **deserters** in: newcomers
   with scrubbed sleeves, no colors, and a professional interest in
   stairs nobody checks their war record on. The tavern's long table
   changes accents; the population of the wards changes trade.

   **The figure in the square.** The day of the coup, everyone in
   Jericho behaves exactly the same except one: a **grey figure** in
   court boots stands in the town square and does not leave. It is the
   old king's adviser — the person who spent a kingdom, a war and a
   garrison buying one-way passage below, and was refused: the Gate
   kept the payment and did not keep the buyer. They stop you in the
   street, politely, often, and ask about your venture — the deepest
   room, the price of things, what the stone was pretending to be —
   always checking your sums against a ledger only they can read. And
   when you are genuinely near the Gate — the ninth depth witnessed,
   your bestiary nearly whole, the lore carried — the questions stop
   being questions: they offer a fortune, counted out in coin too new
   to be dirty, for your maps and your bestiary. Sign, and the run is
   over — a game over that is not an ending.

   **The dream loop.** Take the sale (or take the duty and pass the
   lamp) and a **new game+** begins: your successor wakes in Jericho at
   the very beginning, the whole past life just a dream — but with all
   the stats in place, and the bestiary remembered like a nightmare
   someone read aloud. Each loop the things below have *heard a keeper
   is coming*: they are stronger (HP and attack rise every tier) but
   better worth the trouble (loot value rises to match). When you
   become the **Gatekeeper** for real, you may keep living — or **pass
   the lamp**: a fresh successor line begins, Gate-Touched (the first
   death of every delve refuses them, once), and their endgame is
   different: at the ninth depth the Gate is *held* — by the previous
   character, changed. Taking it from them is the fight; after that the
   coronation stands. The loop closes on itself as long as there is
   anyone left ambitious enough to dream.

   **And beneath the truth, a second layer of wrong.** Jericho technically
   falls under the kingdom, and the kingdom's paper still finds its way
   in: thirteen scraps of decree, gossip and paperwork — no army ever
   comes to collect; the tax assessors' ledgers came back by cart while
   the assessors stayed below; every exile the kingdom wants forgotten
   is shipped in; one road in and no road out; the old, dying king's
   agents in their court accents, gently asking divers what cures age
   down there, paid from a mint nobody has seen, working from one line
   translated wrong (*HE WHO HOLDS THE GATE SHALL NOT DIE* — the line
   continues, unhelpfully, *HE SHALL NOT DIE EVER, WHICH IS DIFFERENT*).
   Rumors are found the way truths are: the sexton's pretended gossip,
   the polite strangers in the Lamp's corner, the clerk off the record,
   a dead man's court papers, the pawnbroker who has priced everything,
   and the placements in old stonework. The codex keeps both piles —
   *what the Holy Gate sings* against *what the dark says*, and below
   them, *what the kingdom says*, which is mostly mistold, self-serving,
   and — here is the cruelty of it — **almost all of it true**. None of
   it advances what the Gate asks of you. The Gate does not deal in paper.
   And the codex is a whole codex now, not a scrap: it recites **every
   fragment you know**, full church-line against full dark-line, all the
   crown's scraps you have collected, and counts what still sings only
   one verse — because six truths is a collection, and collections need
   reading.

10. **The Threshold.** When the dark has told you enough — six truths,
    the three great horrors of the deep given their deaths, the ninth
    depth witnessed, five graves paid for, and a child left behind who
    will outlive you — the descending stairs stop being stairs. The
    DESCEND chip becomes **THE GATE**. What waits there is old and vast
    and *tired*, holding a door the way a jaw holds a scream, and its
    face does something nothing down here has ever done: it is
    **relieved**. Take the duty and you become **the Gatekeeper** — a
    god of the small local kind: the Gate gives you the last truths,
    raises body and soul, and thereafter *refuses* to let you die.
    Refuse the duty and you climb back into a city you now understand,
    carrying the relief of an abandoned god for the rest of your short
    life.

    **The reckoning — the endings of the keeper.** A keeper keeps living,
    and the Gate of Openings gains two door-marks: **Keep the watch** (a
    season at the threshold; the duty pays its keeper in change — one
    measure +1) and **Descend — let the Gate look at what you have
    become**. What it sees, it answers in kind:

    - **All four measures grown past mortal counting** (Strength, Agility,
      Wits and Will each at 100): you are not overwhelmed, you do not go
      mad, your body does not fail — **you resist the call and close the
      Gate**. The city goes silent like held breath; the horrid things
      thin, sicken, and die out within the year. You remain as an
      immortal hermit, understanding you sacrificed the deepest human
      measure of all — what we interpret as soul, or being, perhaps
      existence; there is no human word for it. **This is the only time
      the game truly ends.** The cosmology remembers the closure: every
      life afterwards is lived in a city behind which lies a silence the
      old songs refuse to explain.
    - **Wits at 100 + Will at 100**: understood the incomprehensible
      patterns *and* answered the call on your own terms — you mutate,
      but stay a person: a **sentient Keeper** on the far side. Saves,
      heirs and future lives find you standing by the Gate of Openings,
      and they can **talk to you**: you will not want new divers to
      suffer the fate worse than death, and your word is worth one
      truth, given freely, once.
    - **Wits alone at 100**: you comprehended the alien logic — and
      understanding is a doorway the Gate walks through. You mutate and
      **submit**, taking your place among the keepers of the gate: not a
      person who holds the door, a feature of the doorway.
    - **Strength alone at 100**: the body keeps its shape; the eyes go
      the color of old coins in black water, the nails lattice into
      chitin — a **recognizable mutant**, knowable across a square. You
      keep your self, and keep the watch.
    - **Agility alone at 100**: your outline changes into something else
      — no footprints, a reflection that lags half a step, a shadow that
      arrives before you move. You keep your self, and keep the watch.
    - **Combinations** tell the truth about the whole body; and a
      keeper grown in **nothing**: overwhelmed, unable to comprehend,
      body failing the forces at hand — mutated, mad, into **one of the
      creatures of the forgotten city**. The thing the survivors will
      learn to fear was, until that night, a person with a name, a
      knife, and a child. The heir still wakes, and the lamp still
      passes; Jericho names the new horrors wrong, and always will.

11. **Death & the blood line.** Death is permanent — but a child of 14 or
   more *continues*: the save stands, you take over the heir with half your
   old body's leanings plus their taught "spark" for stats, the house and
   its upgrades, your good weapons, and 15g (inheritance is taxed).

   **The posthumous heir.** Die childless but with a living wife, and the
   midwife climbs the stair before the wax on your name dries: she was
   with child — yours, dated to the week you went down. Then seventeen
   years pass *in the world, not to a fade-out*: NPCs age their thousands
   of weeks, wed, and die of age — the old grandmothers go in the first
   winters, new faces arrive with the carts, the street crowd it replaced
   never knew you. Your widow may live to meet the heir she raised on
   your stories and her own unkind addenda; or Jericho raises the child
   on leavings, and your mother's grave is under the Church's slates with
   your name in her book, spelled right. You take over the heir at 17
   with a spark the single bed left bright, one house richer in grief —
   and the Gate's blood condition carried forward, not skipped. Dead with
   nothing at all? The save is wiped. A widowed spouse is remembered in
   the world — and courting your own parent is, correctly, impossible.

## Systems summary

- Stats: STR/AGI/WIT/WLL, born at 1; checks are stat + one caught d6 vs the
  band-graduated tariff (wounds and ils weigh the stat down).
- Stamina economy gates everything: delving, training, burial — and
  honest work, which spends it at a loss. Stamina can run into **debt**:
  it may sink to -25, and crossing under zero (then again at -8, -16,
  -24) makes the body take a payment in **flesh** (a wound) or in
  **sickness** (an *unwell* entry); both penalize every check. Past -25
  every step is a **death roll** (d10 + Will against the body). Eating
  climbs you back out; the loan ledger resets on solid ground.
- Two ledgers of hidden lore: 9 truth fragments (they feed the Gate's
  conditions) and 25 kingdom scraps (they feed only the city's
  misreading of itself). Neither ledger mentions the other. Twelve of
  the kingdom's scraps arrive on the crown-arc clock — adviser,
  wedding, houses, regent, legions, coronation, withdrawal, coup, war,
  deserters, the adviser's failure, the grey figure — and are
  therefore different news depending on whether you read them as a
  17-year-old delver or as your own child.
- **One Opening, a hundred floors.** The cracks under Jericho turned out
  to be one road straight down: **the Opening Beneath Jericho**, floors
  1-100, plus **deep entrances** that skip you partway (the Maw opens at
  floor 26, the Debt Vaults at 51, the Ninth Seam at 76, the Barrow
  Cellars at 26). Every five floors the world changes **band**: twenty
  bands, each with its own name, palette, floor-dressing and air — from
  **The Street Below** (clean cobbled rooms a town could use: market
  counters, chapel pews, bath water, barracks bedrolls, school desks) —
  through the Cellar Ward, the Tannery Dark, the Gilt Ossuary, the
  Drowned Chapel (a nave flooded to the ankles, candles burning under
  the water), the Root Warren, the Coal Gallery, the Suture Halls, the
  Womb Vaults, the Choir of Teeth, the Marrow Roads, the Flayed
  Gardens, the Weeping Stacks, the Nail Chapel, the Long Birth, the
  Hunger Archive, the Second Skin, the Mother's Kitchen, the Nerve
  Forest — down to **The Mouth**: nightmarish organic flooring, crying
  faces in the tiles and in the walls themselves, limbs that come out
  of the walls and move, blood pools everywhere, and a floor that
  pulses like something breathing. The deeper you go, the worse it
  gets, and the enemies scale with it (tier pools by band, plus a
  per-floor growth in enemy grit and landlord weight).
- Every **fifth floor keeps a landlord** (7 lineages: 3 beasts, 4
  alien persons) — guaranteed on floors 5, 10, ... 100, and on no other
  floor. Landlords can grant truth fragments, trade, assign
  errands, and become permanent non-hostile **pacts** once an errand is
  honored. Their stats scale with the floor's danger tier.
- The landlords are **bodies**: bespoke sprites that walk their rooms,
  come to meet you at arm's reach, and survive a fight you flee; only a
  killed landlord is done.
- **Torches in the delve rooms start dark**, one beside an exit of each
  room. Step on one to light it; light marks the room on your map.
- **The Gate is at the bottom.** The stair down on floor 100 is not a
  stair: it is the Gate the whole descent was for. Until its six
  conditions are kept it is shut, and it tells you, patiently, what it
  wants of you.
- The Flayed Lamp keeps **tavern music**: a slow A-minor shanty - a thin
  fiddle playing sparse, held notes in four breathing phrases over a
  descending lament bass - quiet under the rain, on while you are in the
  room, off when you leave, delve, or mute.
- The **Pawnbroker buys used gear**: weapons and armor you swapped out of
  your slots, at two-fifths of their pack value, priced per piece with the
  wear named honestly. The Grave-Market still weighs loot; the pawn only
  wants equipment.
- **Sleep happens where you lay down** — waking no longer teleports you to
  the middle of the house. And **climbing up in a delve puts you on the
  upper floor's stairs down** — where the staircase actually comes out —
  not on the far room's way up.
- Aging: no time limits, but years pass as you train, delve, and rest;
  max HP declines past 40. Jericho keeps the receipts.
- Inventory is slot-capped; the Deep Cellar upgrade adds 8 slots and lets
  a spouse trickle in salvage coin.
- Saves: localStorage (`openings_save`), wiped on death *unless a grown
  heir continues the line*; F5/F9 manual. Dungeon fog/visited data is
  serialized as sets and revived on load.

## Status: draft

Deliberately skeleton-clean: one city map, one hundred-floor opening,
menu-driven facilities, one combat screen. Obvious next steps: interior
scenes for facilities, more enemies/loot per band, torch light radius as a
resource, deep-city factions, the adult-child inheritance as a playable
continuation.
