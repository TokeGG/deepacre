# Deepacre wiki

Everything in the game, counted from its own files. Version 0.9.8. The [web version](https://tokegg.github.io/deepacre/wiki/) has pictures of all of it, a search, a playtime calculator and a price list for the forge.

![The valley cut open: a hollow tree, its roots and two buried rooms](wiki/hero_small.webp)

**Contents:** [How much is in it](#how-much-is-in-it), [How long it takes](#how-long-it-takes), [Machines](#machines), [The night line](#the-night-line), [Bosses](#bosses), [Creatures](#creatures), [Biomes](#biomes), [Rooms](#rooms), [Gear](#gear), [Items](#items), [Recipes](#recipes), [Furniture and treasure](#furniture-and-treasure), [Orchard and farm](#orchard-and-farm), [People, goals and events](#people-goals-and-events), [How this was counted](#how-this-was-counted)

## How much is in it

### Bosses

| What | How many | How that is made up |
|---|---|---|
| Different bosses | 3,002 | 38 body plans, 79 of each. Plus one story boss, the kiln beast |
| With coats and moods counted | 840,560 | 3,002 × 40 materials × 7 moods |
| Names | 1,200 | 20 titles × 60 surnames, and 99 epithets |
| Attacks | 18 | 8 of them belong to one family of bosses only |
| Ranks | 9 | 700 life at rank 1, 15,200 at rank 9 |
| Poses drawn for each | 18 |  |


### Creatures

| What | How many | How that is made up |
|---|---|---|
| Different creatures | 5,016 | 38 body plans, 132 of each |
| And the first seven | 7 | they still live near the surface |
| With coats and moods counted | 2,347,488 | every material and mood that can go together |
| Ways of fighting | 10 |  |
| Moods | 11 | four of them add an attack |
| Poses drawn for each | 13 |  |


### Machines

| What | How many | How that is made up |
|---|---|---|
| Kinds of machine | 19 | nine for the yard, the trees and the rock, and ten you set down where you like |
| Things to improve | 41 | how quick, how far, and one thing more |
| Steps | 410 | ten to each |


### Items

| What | How many | How that is made up |
|---|---|---|
| Items to carry | 139 | 15 rock and ore, 19 bars and parts, 6 off creatures, 9 boss trophies, 9 rare finds, 8 seeds and pips, 11 crops and farm goods, 6 fish and bait, 14 food, 10 machines you set down, 15 things you set down, 17 keepsakes and special things |
| Recipes | 126 | at 11 pages of the bench |
| Charm names | 8,000 | 12 powers, 5 grades |


### Gear

| What | How many | How that is made up |
|---|---|---|
| Pieces you wear or carry | 21 |  |
| Tiers | 1,050 | 50 for each piece |
| Abilities to learn | 64 | at set tiers |


### Furniture and treasure

| What | How many | How that is made up |
|---|---|---|
| Different pieces | 450 | 228 for floors, 52 that give light, 41 for walls, 129 treasures |
| Materials, colours, finishes | 20, 24, 10 |  |
| All combinations | 2,160,000 | 418 × 20 × 24 × 10 |


### Rooms

| What | How many | How that is made up |
|---|---|---|
| Rooms in a new valley | about 429 | 2 are made by hand, the rest are rolled |
| Added with every new country | about 98 | and ten more for every layer below |
| Kinds of room | 209 | 644 names for them |
| Room names | 1,004,640 | 60 × 644 × 26 |
| Different floor plans in a test of 20,000 | 19,997 | so about one in 1,500 repeats a plan, with other contents |


### Biomes

| What | How many | How that is made up |
|---|---|---|
| Kinds of land above ground | 11 | plus the four of the home valley |
| Twists on top | 16 |  |
| Materials the deep is made of | 40 |  |
| Airs that hang in it | 32 |  |
| Underground biomes | 1,280 | 40 × 32 |
| Kinds of country | 225,280 | 11 × 40 × 32 × 16 |


### Everything else

| What | How many | How that is made up |
|---|---|---|
| World events | 94 | none repeats until 60 others have happened |
| Neighbours | 6 |  |
| Farm animals | 5 |  |
| Crops | 7 |  |
| Fish | 5 |  |
| Trees to plant | 3 |  |
| Story goals | 33 |  |
| Looks for your own character | 9.6 × 10^23 | 18 things to change |


## How long it takes

The game never ends, so it depends on where you call it finished.

| Finish line | Perfect play | Skilled rush | Taking your time |
|---|---|---|---|
| Light all ten lamps and see the end of the story | 8.7 h | 15 h | 36 h |
| One blade to tier 50 | 8.7 h | 15 h | 39 h |
| All 21 pieces to tier 50 | 8.7 h | 23 h | 90 h |
| See every creature and boss drawing, on top of that | 73 h | 465 h | 1,691 h |

- **Shortest:** nobody can see the end of the story in under **8.7 hours**, because the night train takes one finished job an evening and there are forty. Tier 50 waits for the tenth lamp, so all 21 pieces of gear take at least **8.7 h**.
- **Longest:** taking your time, all the gear is about **90 h**, and every creature and boss as well about **1,691 h**. After that the valley still goes on.

**The equation**

```
T = (1 / 3600) x sum of N_i x s_i          T in hours
N_i  how many times you have to do a thing (fixed by the game)
s_i  how many seconds it takes you       (your pace)

Deeds for one piece of gear:  N = sum from t = b + 1 to 50 of floor(a + c x t)
  the blade: a = 5, c = 2, b = 5, so N = 2,745 creatures
Boss fight in seconds:        0.28 x life / (20 x 1.05^(t - 5)) for a blade of tier t
Seeing all of n kinds:        about n x (1 + 1/2 + 1/3 + ... + 1/n) meetings
```

What a full set of gear takes:

| To do | Times (N) | Perfect (s) | Rush (s) | Gentle (s) |
|---|---|---|---|---|
| Get going: tools, first trees, star iron | 1 | 900 | 14,400 | 90,000 |
| Bosses beaten | 189 | 18.343 | 77.7 | 352.1 |
| Creatures beaten | 2,244 | 0.86 | 4 | 14 |
| Rooms opened and emptied | 440 | 2.5 | 30 | 120 |
| Tiles dug | 16,808 | 0.048 | 0.4 | 1.5 |
| Fish landed | 840 | 5.95 | 8 | 15 |
| Trees felled | 1,132 | 0.9 | 3 | 10 |
| Bushes cut | 941 | 0.3 | 2 | 8 |
| Trees planted | 409 | 0.7 | 5 | 30 |
| Beds harvested | 892 | 0.5 | 2 | 6 |
| Boulders broken | 316 | 0.7 | 3 | 8 |
| Meals eaten while hurt | 968 | 0.3 | 0.5 | 2 |
| Things made and forged | 4,722 | 0.1 | 0.3 | 1 |
| Nights slept to turn the day | 97 | 8.1 | 45 | 0 |


## Machines

Nineteen kinds work by themselves, out of the shared chest and back into it. Every kind starts slow, and each thing about it can be improved in ten steps. The bench goes to step 2 at first, and one further for every lamp lit on the night line.

| Machine | What it does | What improves, at first and after ten steps |
|---|---|---|
| Sorting arm | Packs the shared chest tighter, so that it holds more of everything. | Neater stacks: 1.2 times the room to 3.2 times the room |
| Market barrow | Sells whatever the shared chest is nearly full of, so that nothing has to stop. The coins go to everybody. | Rounder wheels: every 15.0 s to every 2.3 s; Better patter: 50% of the market's price to 100% of the market's price |
| Kitchen hand | Cooks one dish over and over, out of the shared chest. You say which. | Sharper knives: every 40.0 s to every 6.0 s; Nothing thrown away: nothing to 40 in 100 cost nothing |
| Stone crusher | Breaks spare stone into sand, and now and then finds something in it. | Harder jaws: every 12.0 s to every 1.8 s; Closer look: 4 in 100 hold a find to 34 in 100 hold a find |
| Cog cutter | Cuts bars into cogs, and into rails if you ask it to. | Sharper wheel: every 24.0 s to every 3.6 s; Finer cuts: nothing to 40 in 100 cost nothing |
| Root drill | Mines the nearest ore in reach and sends it to the shared chest. | Quicker bit: every 10.0 s to every 1.5 s; Longer arm: 3 tiles to 13 tiles; Finer teeth: nothing to 50 in 100 give one more |
| Steam engine | Burns coal, and every other machine runs quicker while it does. | More steam: 15% quicker machines to 65% quicker machines; Lagged pipes: nothing to each coal lasts 200% longer |
| Eel trap | Fishes by itself. It has to stand beside water. | Wider mouth: every 60 s to every 9.0 s; Better bait: nothing to 50 in 100 are better fish |
| Field hand | Harvests ripe garden beds and sows them again. | Quicker fingers: every 10.0 s to every 1.5 s; A longer round: 2 beds to 26 beds; Clean picking: nothing to 50 in 100 give one more |
| Brick oven | Bakes spare clay into bricks and spare sand into glass. | Better draught: every 20.0 s to every 3.0 s; Thicker walls: nothing to 40 in 100 cost nothing |
| Pear picker | Picks a tree's ripe fruit into the shared chest. | Lighter step: every 15.0 s to every 2.3 s; Soft gloves: nothing to 50 in 100 give one more |
| Copper press | Turns spare copper into fittings. | Heavier wheel: every 12.0 s to every 1.8 s; Waxed dies: nothing to 40 in 100 cost nothing |
| Sawyer | Fells the wild trees near it. They grow back in a day. | Longer saw: every 30.0 s to every 4.5 s; Longer walk: 20 steps each way to 80 steps each way; Straight cuts: nothing to 50 in 100 give one more |
| Self-feeding hopper | Smelts spare ore into bars. | Bigger bellows: every 20.0 s to every 3.0 s; Hotter fire: copper bar to copper bar, iron bar, silver bar, star bar; Tighter lid: nothing to 40 in 100 cost nothing |
| Snare | Set it in a room below. It takes hide, carapace or essence, whichever lives there, and more of it further down. | Lighter trigger: every 90 s to every 13.5 s; Wider net: nothing to 50 in 100 give one more |
| Water loom | Weaves spare fiber and wool. | Smoother shuttles: every 24.0 s to every 3.6 s; More to weave: bolt of cloth to bolt of cloth, rope, candle, dye; No loose ends: nothing to 40 in 100 cost nothing |
| Sprinkler | Keeps a tree or the garden beds watered. | Bone meal in the water: nothing to 40% quicker growth |
| Farmhand | Fills the trough and gathers from your animals before you are up. | More patience: 2 animals to 12 animals; Warm hands: nothing to 50 in 100 give one more |
| Relic tumbler | Turns a fossil and a heap of stone over and over, until there is a relic. | Finer grit: every 180 s to every 27.0 s; Slower drum: nothing to 40 in 100 cost nothing |


## The night line

The story is a railway under the game: ten stops, ten lamps, three jobs at each and then whatever has the lamp. The night train takes one finished job an evening, from seven. Stops can be visited by coach once they are open.

| Stop | Counts from | Jobs | Who has the lamp | Roots then reach | Forge then goes to |
|---|---|---|---|---|---|
| 1. Lantern Halt | 0 m | Clear the first mile of tunnel; Find the first lost passengers; Put three lamps on the platform | Old Wick, 1,540 life | 138 m | tier 14 |
| 2. Bakers' Cross | 30 m | Breakfast for the track gang; Follow the smell to Gran's counter; Find whatever has been at the flour | Unclaimed, 1,540 life | 198 m | tier 18 |
| 3. Seedling Road | 60 m | Plant eight trees past the glass desert; Find the ones who tried to walk; Keep the creatures off the saplings | Mother Bramblejack, 2,640 life | 278 m | tier 22 |
| 4. The Glasshouse | 100 m | Four hundred panes; Meet twenty creatures nobody has drawn; Something for every wall | The Signalwoman, 4,180 life | 398 m | tier 26 |
| 5. Claybank | 170 m | Bricks for the engine shed; Move two elders out of the tea room; Take your gear five tiers further | Coalscuttle Jack, 6,160 life | 518 m | tier 30 |
| 6. Long Water | 284 m | Find the letters he never posted; Find the two who knew him; Sails and lines for the ferry | Slow Margaret, 8,800 life | 638 m | tier 34 |
| 7. The Hollow Ballroom | 400 m | Furnish the ballroom; Play the band back into tune; A supper for two hundred | Lady Paddlewick, 12,540 life | 758 m | tier 38 |
| 8. Star Stair | 520 m | Follow the light that moves; Answer the light; Take your gear eight tiers further | The Cinder Aunt, 17,600 life | 878 m | tier 42 |
| 9. Hollowroot Yard | 640 m | Find the ones who have seen him; Move three elders off the roots; Keep watch while Sella looks | Grandfather Tangle, 24,200 life | 938 m | tier 46 |
| 10. The Last Stop | 760 m | Follow the other set of footprints; Rails, all the way to the end; Find the last of the thirty-one | The Eleven-Forty, 33,440 life | 998 m | tier 50 |


| Reward for a lamp, one of three each time | What it does |
|---|---|
| The ferryman's knot | Fish come up two at a time |
| Conductor's whistle | Call the coach from anywhere above ground: it is in the menu |
| The express | Dash underground as well, and in the air |
| The surveyor's map | The map draws rooms nobody has opened yet, near any you have |
| The fifth bell | Every fifth blow lands four times as hard |
| Quick fingers | Pots, chests and loose finds open themselves as you walk past |
| Hobnailed boots | Kick off a wall to jump again, as often as there are walls |
| A light that follows | A small lamp goes with you, and burns whatever comes near |
| Guard's van | Animals and hives give you double |
| The night shift | From seven in the evening you hit half as hard again |
| The return half | Once a day, what should have been the end of you isn't |
| Second helpings | Food mends twice as much |
| Sella's apron | What you pick is sown again at once, if you have the seed |
| Standing room only | With three hearts or fewer you hit twice as hard |
| The guard's elbow | Whatever hits you is hit back, twice as hard as you could |
| The toll gate | Every creature you beat pays you five coins |
| Left and right luggage | Every chest holds twice as much |
| The porter's wings | One more jump in the air, on top of any your boots give you |


### Crewing the train

The thirty ordinary rides can be played, alone or with friends, for about three minutes each: feed the fire, mind the load, keep the lamp lit, catch the post, and choose the road at the points. The load gets there whatever happens, and you can sit inside instead. Three marks to earn: on time, load whole, half the post. Each is a stamp for the train, and all three together give a fourth ticket to pick from.

| Stretch | What it pays | Where |
|---|---|---|
| Low arches | coins | from stop 1 |
| Brambles | coins | from stop 3 |
| Callers | parts | any stop |
| Chewers | parts | any stop |
| Coaling stage | coal and a hot pie | any stop |
| The long gallery | coins | from stop 7 |
| The edge | coins and bags | from stop 10 |
| High water | bags | from stop 6 |
| Moths | parts | any stop |
| Under glass | bags | from stop 4 |
| The post | bags | any stop |
| The roots | bags | from stop 9 |
| The flour store | bags | from stop 2 |
| The slip | coins | from stop 5 |
| The falling stair | coins | from stop 8 |


| Part for the train | What one step does | Three steps |
|---|---|---|
| Firebrick | The fire burns down a seventh slower | 2 + 4 + 6 stamps |
| Storm glass | The lamp holds out half as long again, and at the third step lights itself | 2 + 4 + 6 stamps |
| A long net | Bags and coins come to you from further off | 2 + 4 + 6 stamps |
| A plough | Whatever clings to her comes off a blow sooner | 2 + 4 + 6 stamps |
| Handrails | What sweeps the train hurts a heart less | 2 + 4 + 6 stamps |
| A bigger shovel | Every shovelful gives a quarter more fire | 2 + 4 + 6 stamps |
| A stove in the van | One hot meal a ride: four hearts | 2 + 4 + 6 stamps |
| Spare straps | One more strap on the load | 2 + 4 + 6 stamps |
| The big whistle | Pull it to throw everything off its feet. It costs some fire, and less each step | 2 + 4 + 6 stamps |


## Bosses

Nearly every stretch of the deep has one, asleep until you wake it. The game calls them elders. 3002 drawings: 38 body plans, 79 of each.

![Six of each boss](wiki/wall_bosses.png)

| Rank | Life | Hearts a hit | Trophy | Great parts | Coins |
|---|---|---|---|---|---|
| 1 | 700 | 4 | Cracked horn | 1 | 40 |
| 2 | 1,200 | 6 | River tooth | 1 | 80 |
| 3 | 1,900 | 8 | Ember gland | 2 | 120 |
| 4 | 2,800 | 10 | Frost plume | 2 | 160 |
| 5 | 4,000 | 12 | Storm scale | 3 | 200 |
| 6 | 5,700 | 14 | Glass eye | 3 | 240 |
| 7 | 8,000 | 16 | Hollow crown | 4 | 280 |
| 8 | 11,000 | 18 | Star marrow | 4 | 320 |
| 9 | 15,200 | 20 | First heart | 5 | 360 |


| Attack only they have | Who | What to do |
|---|---|---|
| Boulder | apes, crabs, gargoyles, golems, moles, shellbacks, walking trees | Rolls stones along the floor. Jump them. |
| Spores | automatons, floaters, octopuses, sprouts, toadstools | Leaves puddles that burn. Stand between them. |
| Flurry | birds, imps, knights, mantises, striders | Steps and stabs, one after another. Back away, then answer. |
| Bounce | walking fish, hands, hoppers, slimes, totems | Comes down three times running. Run under it. |
| Blink | flyers, ghosts, jesters, owls, scarecrows | Goes, and comes back behind you. Turn round. |
| Stampede | beasts, runaway carts, crawlers, stags | Runs wall to wall, more than once. Jump it each time. |
| Breath | drakes, hydras, maws, serpents | Breathes along the floor and up. Get behind it. |
| Sting | mimics, scorpions, spiders | Strikes where you stood a moment ago. Keep moving. |

A blow that misses leaves it dazed, and dazed hits count double. It changes at two thirds and at one third of its life. It is back 18 minutes after you beat it, 12% tougher each time, up to ten times.

## Creatures

5,016 of them: 38 body plans, 132 of each. The picture shows the first ten of every plan.

![Ten of each creature](wiki/wall_creatures.png)

| Body plan | Fights like this | Life | Speed | Leaves |
|---|---|---|---|---|
| Apes | Slams: heavy and slow, with a blow that shakes the floor | ×0.7 | ×1.3 | hide |
| Automatons | Lobs: throws something up and over that bursts where it lands | ×1.5 | ×0.9 | carapace |
| Beasts | Swings: raises an arm and brings it down | ×1 | ×1.15 | hide |
| Birds | Swings: raises an arm and brings it down | ×0.8 | ×1.5 | hide |
| Runaway carts | Charges: lowers its head and runs until it meets a wall. Jump it | ×1.2 | ×1.4 | carapace |
| Crabs | Guards: its shell faces you. Hit it from behind, or while it rests | ×1.2 | ×1.2 | carapace |
| Crawlers | Crawls: walks at you. Touching it hurts | ×1.6 | ×1.3 | carapace |
| Drakes | Shoots: throws a hot shot straight at you | ×0.8 | ×1.5 | hide |
| Walking fish | Leaps: crouches, then jumps | ×1 | ×0.9 | hide |
| Floaters | Drifts: floats through walls towards you | ×1.2 | ×0.8 | essence |
| Flyers | Drifts: floats through walls towards you | ×0.8 | ×1.7 | essence |
| Gargoyles | Leaps: crouches, then jumps | ×1.5 | ×1 | carapace |
| Ghosts | Drifts: floats through walls towards you | ×1.3 | ×1.1 | essence |
| Golems | Slams: heavy and slow, with a blow that shakes the floor | ×0.9 | ×0.9 | carapace |
| Hands | Leaps: crouches, then jumps | ×1 | ×1.3 | hide |
| Hoppers | Leaps: crouches, then jumps | ×1.1 | ×1 | hide |
| Hydras | Shoots: throws a hot shot straight at you | ×0.9 | ×0.8 | hide |
| Imps | Swings: raises an arm and brings it down | ×1 | ×1.1 | hide |
| Jesters | Lobs: throws something up and over that bursts where it lands | ×0.9 | ×1.4 | essence |
| Knights | Swings: raises an arm and brings it down | ×1.5 | ×0.9 | carapace |
| Mantises | Swings: raises an arm and brings it down | ×0.8 | ×1.4 | carapace |
| Maws | Burrows: goes under the floor and comes up beneath you. Watch for the mound | ×1.7 | ×0.8 | essence |
| Mimics | Leaps: crouches, then jumps | ×1.3 | ×1.1 | carapace |
| Moles | Burrows: goes under the floor and comes up beneath you. Watch for the mound | ×1.1 | ×1 | hide |
| Octopuses | Lobs: throws something up and over that bursts where it lands | ×1.2 | ×1 | essence |
| Owls | Leaps: crouches, then jumps | ×1.1 | ×1 | hide |
| Scarecrows | Swings: raises an arm and brings it down | ×1.1 | ×0.9 | hide |
| Scorpions | Swings: raises an arm and brings it down | ×1 | ×1.2 | carapace |
| Serpents | Swings: raises an arm and brings it down | ×0.9 | ×1.2 | hide |
| Shellbacks | Guards: its shell faces you. Hit it from behind, or while it rests | ×1.4 | ×0.8 | carapace |
| Slimes | Leaps: crouches, then jumps | ×1.6 | ×0.8 | essence |
| Spiders | Leaps: crouches, then jumps | ×1.2 | ×1.2 | carapace |
| Sprouts | Shoots: throws a hot shot straight at you | ×0.55 | ×0.7 | essence |
| Stags | Charges: lowers its head and runs until it meets a wall. Jump it | ×1.1 | ×1.3 | hide |
| Striders | Swings: raises an arm and brings it down | ×0.8 | ×1.5 | hide |
| Toadstools | Lobs: throws something up and over that bursts where it lands | ×1 | ×1 | essence |
| Totems | Slams: heavy and slow, with a blow that shakes the floor | ×1 | ×0.6 | carapace |
| Walking trees | Slams: heavy and slow, with a blow that shakes the floor | ×0.9 | ×0.7 | essence |


| Mood | Life | Speed | Drops |
|---|---|---|---|
| Ancient | ×2.2 | ×0.7 | ×2 |
| Burning | ×1 | ×1.1 | ×1.5 |
| Grumpy | ×1.1 | ×1.15 | ×1.4 |
| Frosted | ×1.3 | ×0.75 | ×1.2 |
| Gilded | ×1.4 | ×1 | ×3 |
| Glowing | ×1 | ×1 | ×1.2 |
| Fidgety | ×0.9 | ×1.3 | ×1 |
| Dozy | ×0.9 | ×0.55 | ×0.9 |
| Crackling | ×0.9 | ×1.25 | ×1.4 |
| Portly | ×1.7 | ×0.8 | ×1.3 |
| Hasty | ×0.8 | ×1.5 | ×1.1 |


## Biomes

225,280 kinds of country above ground and 1,280 biomes below it.

| Land | Most common ore | Weather | Names |
|---|---|---|---|
| Dunes | Prism | dust | Dunes, Waste, Barrens, Sands, Flats |
| Ember lands | Sunstone | embers | Cinderland, Ashfall, Burnt Mile, Emberfield, Furnace Land |
| Fens | River pearl | mist | Fen, Marsh, Shallows, Reedland, Mire |
| Frost lands | Silver | snow | Tundra, Snowfields, Icelands, Cold Acre, White Mile |
| Golden woods | Copper | leaves | Goldwood, Harvest Land, Long Autumn, Amberwood, Barleyfield |
| Meadows | Coal | petals | Meadow, Downs, Commons, Green Acre, Pasture |
| Moss woods | Iron | spores | Old Wood, Mossdeep, Greenhush, Underleaf, Fernland |
| Night lands | Star iron | fireflies | Nightfield, Star Hollow, Midnight Mile, Moonless Land, Lantern Wood |
| Rust lands | Iron | dust | Ironworks, Rustlands, Broken Yards, Engine Graves, Slag Mile |
| Tidelands | Brine salt | mist | Tidelands, Saltmere, Lost Harbour, Drowned Coast, Pearl Shore |
| Violet heaths | Root amber | petals | Heath, Plumlands, Lavender Mile, Hollow Garden, Dreamfield |


<details><summary>16 twists</summary>

| Twist | What it changes |
|---|---|
| Broken | gorges ×3 |
| Drowned | pools ×3 |
| Dusky | always half dark |
| Tall | wood ×2.5 |
| Gilded | loot ×1.8 |
| Glowing | plants that shine |
| Hushed | no creatures |
| Weightless | gravity ×0.62 |
| Forgotten | loot ×1.3, old camps and wrecks ×2 |
| No twist | nothing changes |
| Veined | ore ×2 |
| Quickening | root growth ×2 |
| Ruined | old camps and wrecks ×3 |
| Starstruck | star iron near the surface |
| Swarming | creatures ×1.8, loot ×1.4 |
| Wild | bushes ×2, wood ×1.5 |

</details>


<details><summary>40 materials of the deep</summary>

| Material | Ore | Names |
|---|---|---|
| Amber | Root amber | Sap Sea, Amber Rooms, Resin Deep |
| Ash | Sunstone | Ashworks, Cinder Reach, Grey Cellars |
| Bone | River pearl | Ossuary, Rib Fields, Marrow Deep |
| Chalk | River pearl | Chalk Downs, Scholar's Dark, White Works |
| Clock | Copper | Clockwork, Winding Deep, Tick Galleries |
| Cloud | Star iron | Lost Sky, Cloud Cellar, Upside Down |
| Copper | Copper | Coppermile, Verdigris Deep, Kettle Vaults |
| Coral | River pearl | Coral Stair, Reef Beneath, Pink Deep |
| Drift | Brine salt | Driftwood Deep, Shipwreck Country, Keel and Rib |
| Ember | Sunstone | Emberheart, Furnace Sea, Red Below |
| Feather | River pearl | Featherbeds, Roost, Downfall |
| Glass | Prism | Glasswarren, Pane Caverns, Clear Dark |
| Honey | Root amber | Honeydeep, Comb Country, Golden Cells |
| Ice | Silver | Iceheart, Frozen Cisterns, Blue Silence |
| Ink | Star iron | Ink Wells, Blotted Deep, Signature Dark |
| Iron | Iron | Ironwell, Rivet Deep, Anvil Country |
| Jade | Prism | Jade Palace, Green Court, Emperor's Cellar |
| Lichen | Iron | Lichen Flats, Pale Meadow, Slow Green |
| Marble | Silver | Marble Court, Fallen Colonnade, Statue Deep |
| Mirror | Silver | Mirror Maze, Second Valley, Backwards Hall |
| Moss | Coal | Mossfall, Green Under, Soft Deep |
| Obsidian | Star iron | Obsidian Flow, Black Mirror, Nightglass |
| Opal | Prism | Opal Mile, Changing Rock, Milk and Fire |
| Orchard | Coal | Second Orchard, Buried Spring, Rootless Garden |
| Paper | Coal | Paper Stacks, The Unread, Folded Halls |
| Pearl | River pearl | Pearl Beds, Oyster Deep, Moon Shallows |
| Porcelain | Prism | Porcelain Range, Saucer Hills, Glazed Deep |
| Root | Root amber | Rootwood, Heartgrain, Under the Bark |
| Salt | Brine salt | Salt Halls, Brine Vaults, White Galleries |
| Shell | River pearl | Shell Terraces, Spiral Stair, Old Tide |
| Silk | River pearl | Silkworks, Spun Deep, Thread Caverns |
| Star | Star iron | Fallen Stars, Night Beneath, Star Quarry |
| Storm | Silver | Thunderstone, Charge Caverns, Storm Cellar |
| Sulphur | Sunstone | Sulphur Steps, Yellow Springs, Matchhead |
| Tar | Coal | Tar Pits, Pitch Black, Sticky Dark |
| Thorn | Root amber | Thornwarren, Briar Deep, Hedge Below |
| Tide | Brine salt | Sunken Quays, Tidehall, Drowned Streets |
| Toy | Copper | Toy Cupboard, Nursery Deep, Painted Works |
| Velvet | Root amber | Velvet Fungarium, Capwood, Spore Gardens |
| Wax | Sunstone | Waxworks, Candlemas, Dripping Halls |

</details>


<details><summary>32 airs</summary>

| Air | What it changes |
|---|---|
| Plain | nothing changes |
| Ancient | loot ×1.5 |
| Blighted | creatures ×1.7, loot ×1.5 |
| Blushing | nothing changes |
| Breathing | root growth ×1.5 |
| Broken | ore ×1.4 |
| Burning | creatures ×1.3, loot ×1.3 |
| Crowded | creatures ×2, loot ×1.6 |
| Dreaming | nothing changes |
| Drowned | loot ×1.2 |
| Electric | creatures ×1.2, ore ×1.3 |
| Forgotten | creatures ×0.8, loot ×1.4 |
| Frozen | ore ×1.2 |
| Gilded | creatures ×1.2, loot ×1.8 |
| Glimmering | ore ×1.6 |
| Hollow | loot ×1.2 |
| Hushed | creatures ×0.3, loot ×0.9 |
| Merry | creatures ×0.6, loot ×1.2 |
| Midnight | creatures ×1.3, loot ×1.4 |
| Overgrown | root growth ×1.8 |
| Restless | creatures ×1.5, loot ×1.2 |
| Singing | creatures ×0.7 |
| Sleeping | creatures ×0.4 |
| Smoking | ore ×1.3 |
| Solemn | loot ×1.3 |
| Starlit | star iron near the surface |
| Sunlit | creatures ×0.6 |
| Tidal | nothing changes |
| Upturned | gravity ×0.78 |
| Veined | ore ×2.2 |
| Weightless | gravity ×0.62 |
| Whispering | creatures ×0.8 |

</details>


## Rooms

About 429 in a new valley and about 98 more with every country. 19,997 of 20,000 rooms rolled in a test had a floor plan of their own.

<details><summary>209 kinds of room</summary>

| Kind | Called |
|---|---|
| Alchemist | alchemist's, gold room, still |
| Almanac | almanac room, calendar store, room of Tuesdays |
| Amber | amber room, resin cave, golden hollow |
| Apothecary | apothecary, stillroom, herbalist's |
| Aquarium | aquarium, fish hall, tide room |
| Arcade | arcade, fairground, shooting gallery |
| Armoury | armoury, guardroom, barracks |
| Atrium | atrium, winter court, glass hall |
| Attic | upside attic, box room, room above nothing |
| Auction | auction room, going gone hall, lot store |
| Aviary | aviary, dovecote, owl loft |
| Bakery | bakery, cake shop, biscuit works |
| Balloon | balloon loft, gas room, basket store |
| Bandit | bandit camp, hideout, thieves' kitchen |
| Bank | bank, mint, cashier's |
| Barber | barber's, wig room, moustache parlour |
| Barracks | bunk room, guard post, mess |
| Baths | bath house, steam room, laundry |
| Bats | bat loft, upside-down dormitory, guano mine |
| Bedroom | bedroom, dormitory, nursery, attic |
| Bellfounder | bell foundry, clapper store, tuning room |
| Bicycles | bicycle shed, wheelwright's, bell shop |
| Billiards | billiard room, snooker hall, chalk room |
| Bones | bone gallery, ossuary, fossil bed, old seabed |
| Bonsai | bonsai room, very small forest, patient garden |
| Bowls | bowling alley, skittle cellar, ninepin room |
| Broom | broom cupboard, bucket room, caretaker's |
| Buffet | station buffet, bun counter, tea trolley store |
| Burrow | hollow, burrow, den, nest |
| Button | button works, bead vault, thimble room |
| Canteen | canteen, works kitchen, last supper club |
| Cards | card room, gambling den, house of cards |
| Carousel | carousel shed, painted horses, hall of small lights |
| Cartographer | chart room, map store, surveyor's |
| Cellar | wine cellar, root cellar, cold store, undercroft |
| Chandler | candle works, wick room, tallow store |
| Chess | chess club, giant's chessboard, stalemate room |
| Cider | cider house, windfall store, pomace pit |
| Cinema | picture house, projection room, peep show |
| Circus | big top, ring, clown's dressing room |
| Cistern | cistern, reservoir, aqueduct, pump room |
| Clock | clock hall, winding room, belfry |
| Clockmaker | clockmaker's, spring store, cog room |
| Coal | coal hole, stoker's mess, clinker pit |
| Cobbler | cobbler's, boot store, single shoe room |
| Comet | comet room, orrery, hall of near misses |
| Coral | coral room, shell grotto, tide pool |
| Court | courtroom, council chamber, moot hall |
| Crown | crown room, robing room, coronation store |
| Crypt | crypt, mausoleum, catacomb, tomb |
| Crystal | crystal cave, geode, glittering vault |
| Dairy | dairy, cheese store, butter room |
| Dance | dance hall, mirror ballroom, ballet school |
| Dentist | dentist's, tooth museum, waiting room |
| Desert | cactus house, sand room, dune |
| Dollmaker | dollmaker's, puppet theatre, button room |
| Dragon | dragon's hoard, scorched hall, gold bed |
| Drum | drum cellar, rhythm room, marching band store |
| Dungeon | long dungeon, chain room, warden's office |
| Dyer | dye house, colour room, vat cellar |
| Echo | whispering gallery, echo pit, hall of coughs |
| Egg | egg cellar, incubator, henless house |
| Embalmer | embalmer's, jar room, quiet workshop |
| Embassy | embassy, state room, reception |
| Explorer | explorer's club, expedition store, base camp |
| Festival | festival store, lantern room, parade hall |
| Forge | star forge, furnace of the deep, smelting hall |
| Forgery | forger's, room of copies, nearly museum |
| Fortune | fortune teller's, reading tent, crystal room |
| Fossil | fossil hall, bone yard, dig site |
| Foundry | foundry, smithy, engine room, boiler house |
| Fungus | mushroom farm, spore room, toadstool ring |
| Garden | wood with no sky, underground garden, fern grotto |
| Garrison | garrison, watch room, sleeping sentries |
| Geode | great geode, prism cave, mirror cave |
| Giant | giant's pantry, big chair, boot room |
| Glassblower | bubble room, marble works, bottle bank |
| Glassworks | glassworks, bead room, lens shop |
| Gravity | room that leans, falling hall, plumb line room |
| Greenhouse | greenhouse, winter garden, seed vault, orangery |
| Gymnasium | gymnasium, fencing hall, wrestling pit |
| Harbour | dry dock, boathouse, net loft |
| Hatter | hat factory, bowler room, feather store |
| Hermit | hermitage, hermit's cave, quiet cell |
| Hive | honeycomb, wax works, hive |
| Honey | honey house, mead hall, beekeeper's |
| Hospital | cottage hospital, ward, matron's office |
| Hunting | hunting lodge, trophy room, gun room |
| Ice | ice house, frozen cellar, cold room |
| Icecream | ice cream parlour, sundae school, cone works |
| Idol | idol room, offering pit, eel temple |
| Ink | ink well, blotting room, signature hall |
| Insect | butterfly house, moth room, beetle drawers |
| Inventor | inventor's, engine den, prototype room |
| Jeweller | jeweller's, gem room, setting room |
| Kitchen | kitchen, scullery, pantry, bakehouse |
| Labyrinth | labyrinth, maze room, room of doors |
| Lava | ember room, furnace mouth, ash pit |
| Lawyer | solicitor's, will store, room of fine print |
| Letters | post office, sorting room, letter store |
| Library | library, reading room, archive, map room |
| Lighthouse | lamp room, lighthouse, foghorn room |
| Linen | linen cupboard, airing room, quilt store |
| Locksmith | locksmith's, safe room, key store |
| Lost | lost property, umbrella room, left luggage |
| Luggage | trunk room, hall of suitcases, porter's lodge |
| Magic | conjuror's, trapdoor room, rabbit store |
| Maps | globe works, room of wrong maps, compass store |
| Mask | mask maker's, room of faces, carnival store |
| Menagerie | menagerie, beast house, snake house |
| Meteor | crater, star pit, fallen sky |
| Mill | mill, flour loft, grindstone room |
| Mirror | mirror hall, glass gallery, echo room |
| Mirrorsea | still lake, black water, ferryman's hut |
| Monastery | cloister, monk's cell, scriptorium |
| Moon | moon room, tide chamber, pale hall |
| Moot | round table, quarrel room, voting hall |
| Mossery | moss garden, fern cellar, damp room |
| Mourning | mourning parlour, wreath room, black hat store |
| Mud | mud bath, clay hole, wallow |
| Museum | museum, cabinet of curiosities, gallery |
| Music | practice room, organ loft, recording room |
| Nest | enormous nest, twig hall, feather bed |
| Newsroom | newsroom, stop press, yesterday's papers |
| Noodle | noodle bar, soup kitchen, dumpling cellar |
| Nursery | nursery, playroom, toy room |
| Observatory | observatory, star room, lantern room |
| Opera | opera house, prompter's box, costume vault |
| Optician | optician's, spectacle store, eye room |
| Oracle | oracle's cave, vapour room, hall of maybe |
| Orchard | buried orchard, cider press, apple store |
| Organ | pipe room, bellows loft, hymn store |
| Ossuary | bone chapel, skull room, charnel |
| Paper | paper mill, envelope room, pulp cellar |
| Party | birthday room, surprise party, room of paper hats |
| Pawn | pawnbroker's, three balls, redemption room |
| Photographer | dark room, portrait studio, negative store |
| Pickles | pickle vault, vinegar store, jam cellar |
| Pictures | picture gallery, salon, long gallery |
| Pilgrim | pilgrim's rest, sandal room, hostel |
| Pirate | captain's cabin, treasure hold, wreck |
| Poet | poet's garret, room of first lines, rhyme store |
| Potter | pottery, kiln shed, glaze room |
| Printer | print room, newspaper office, type foundry |
| Prison | gaol, lock-up, oubliette |
| Puppets | marionette loft, shadow theatre, string room |
| Pyramid | false tomb, sand trap, painted corridor |
| Radio | wireless room, listening post, static hall |
| Rain | indoor rain, gutter room, drip gallery |
| Relics | relic room, reliquary, saint's cupboard |
| Roots | root cathedral, knotted hall, heartwood room |
| Rope | rope walk, knot school, string library |
| Rose | rose cellar, thorn walk, blue rose room |
| Sailmaker | sailmaker's, canvas loft, tent store |
| Salt | salt chapel, brine room, white gallery |
| School | schoolroom, lecture hall, study |
| Sculptor | sculptor's yard, plaster room, mould store |
| Seedbank | seed bank, sprouting room, bulb cellar |
| Shields | shield hall, heraldry room, helmet store |
| Shipyard | slipway, sail loft, chandlery |
| Shop | shop, market hall, arcade, grocer's |
| Shrine | roadside shrine, offering room, spirit house |
| Sidings | siding, carriage shed, turntable |
| Siege | siege workshop, ram shed, bolt store |
| Signal | lever frame, points room, signalman's rest |
| Skating | skating rink, roller hall, skate store |
| Sleep | dormant hall, sleeping gallery, dream room |
| Smokehouse | smokehouse, larder, salt store |
| Smuggler | smuggler's hole, contraband store, back room |
| Snow | snow globe, sledge store, winter store |
| Spice | spice store, pepper room, curry house |
| Stable | stable, tack room, hayloft |
| Stair | landing, back stairs, room of steps |
| Station | platform, ticket hall, signal box, engine shed |
| Steam | steam organ, boiler loft, whistle room |
| Storm | storm cellar, weather room, wind tunnel |
| Study | professor's study, surveyor's office, astronomer's den |
| Submarine | submarine pen, periscope room, diver's locker |
| Sun | sun room, noon chamber, bright hall |
| Sundial | sundial cellar, shadow room, noon store |
| Sweetshop | sweet shop, toffee kitchen, sherbet mine |
| Swimming | swimming bath, diving board room, changing rooms |
| Swords | sword school, scabbard store, duelling floor |
| Tailor | tailor's, hat shop, costume store |
| Tapestry | tapestry hall, thread room, unfinished story |
| Tavern | taproom, tavern, alehouse |
| Tax | tax office, department of forms, queue |
| Tearoom | tea room, parlour, sitting room |
| Teastore | tea warehouse, tasting room, samovar room |
| Teeth | mouth of a cave, tooth cave, grinning rock |
| Telegraph | telegraph office, code room, wire store |
| Telephone | telephone exchange, switchboard, wrong number room |
| Temple | temple, shrine, sanctum, chapel |
| Theatre | theatre, music hall, ballroom, opera box |
| Throne | throne room, audience hall, king's landing |
| Tomb | king's tomb, burial chamber, painted tomb |
| Translator | translator's, dictionary room, hall of footnotes |
| Treasury | treasury, strongroom, counting house, vault |
| Truffle | truffle wood, sniffing ground, oak cellar |
| Umbrella | umbrella hospital, rain room, brolly store |
| Vein | pocket, lode, diggings, seam |
| Web | silk works, web gallery, spinner's hall |
| Wedding | wedding breakfast, cake room, aisle |
| Whale | belly of something, rib hall, whale gallery |
| Wind | wind organ, draught room, flute cave |
| Witch | witch's kitchen, charm room, cauldron cave |
| Wizard | wizard's study, spell library, orb room |
| Workshop | workshop, toymaker's, printing works, weaver's loft |
| Worms | worm works, compost cathedral, casting room |

</details>


## Gear

21 pieces, 50 tiers each. The bench makes the first few, the forge the rest.

| Piece | Each tier | Deeds to tier 50 | Learns | Called at tier 50 |
|---|---|---|---|---|
| Amulet | mends you sooner | 968 meals eaten | 15: Good appetite; 30: Better appetite; 50: Feast | Warm Heart |
| Axe | 15% more wood | 1,132 trees felled | 10: Clean cut; 30: Cleaner cut; 50: Every ring | Old Quiet |
| Backpack | 5% more of a thing to a slot, and more slots | 1,495 things found | 20: False bottom; 35: Deep pocket; 50: Deeper pocket | Room for One More |
| Belt | 3% more of a thing to a slot, and a slot more each fourth tier | 1,147 pieces carried off | 15: Loops; 30: Seed pouch; 50: Larder | Everything Holds |
| Blade | hits 5% harder than the one before | 2,745 creatures beaten | 10: Back swing; 20: Thirst; 35: Long edge; 50: Both edges | The Last Word |
| Boots | a little faster | 931 things found | 10: Third leap; 25: Underdash; 40: Long stride | Seven Fields |
| Watering can | 4% more from every bed | 892 harvests | 15: Seed keeper; 30: Two seeds; 50: Green flood | First Rain |
| Cloak | safe a little longer after a knock | 2,144 creatures beaten | 15: Long shadow; 30: Longer shadow; 50: No shadow | Nobody Here |
| Compass | chests glint from further off | 458 chests opened | 15: Crowns; 30: Far needle; 50: True needle | The Way Back |
| Gloves | climbs a little quicker | 1,196 pots and boulders broken | 15: Steady hands; 30: Greedy hands; 50: Giant's hands | Gentle Giant |
| Helmet | takes a little more off every knock | 892 hard knocks taken | 15: Hard hat; 30: Thick skull; 50: Thicker skull | Second Thoughts |
| Lantern | a wider light, and ore shows from further off | 5,781 ore dug | 15: Night eyes; 30: Long light; 50: Daylight | Little Sun |
| Pickaxe | 8% quicker, and a thicker wall every second tier | 16,808 tiles broken | 10: Second vein; 30: Rich vein; 50: Mother lode | World's End |
| Merchant's purse | prices 1.5% better, and one more sale a day | 4,312 things sold | 15: Travelling trade; 30: Old friend; 50: Best friend | Never Empty |
| Ring | 1% more luck | 458 chests opened | 15: Lucky chest; 30: Luckier chest; 50: Luckiest chest | Four-Leaf |
| Fishing rod | an easier catch, rarer fish, and now and then two at once | 840 fish landed | 15: Good company; 30: Full line; 50: Always two | The One That Stayed |
| Shield | ready again sooner | 892 knocks taken | 15: Bash; 30: Hard bash; 50: Great bash | Not Today |
| Sickle | 0.4 more fiber from every bush, and seeds more often | 941 bushes cut | 15: Wide sweep; 30: Wider sweep; 50: Whole hedge | New Moon |
| Slingshot | throws harder, and sooner again | 2,144 creatures beaten | 10: Two at once; 30: Heavy stone; 50: Three at once | Long Goodbye |
| Trowel | trees you plant start further along | 409 trees planted | 15: Green thumb; 30: Greener thumb; 50: Evergreen | Beginning |
| Vest | one more heart | 879 hard knocks taken | 15: Second wind; 30: Third wind; 50: Fourth wind | Home by Supper |


## Items

139 things to carry.

### Rock and ore

| Item | Where it comes from | Sells for |
|---|---|---|
| Copper | Dig ore from about 4 m down, with any pickaxe | 1 |
| Wood | Fell trees. Chests | not sold |
| Stone | Break boulders, or dig rock | not sold |
| Coal | Dig ore from about 5 m down, with any pickaxe | 1 |
| Clay | Dug from rock | not sold |
| Sand | Dug from rock. Ivo sells it for 1 coin | not sold |
| Iron | Dig ore from about 18 m down, with a copper pickaxe | 2 |
| Silver | Dig ore from about 44 m down, with an iron pickaxe | 4 |
| Sunstone | Dig ore from about 74 m down, with a silver pickaxe | 8 |
| Star iron | Dig ore from about 184 m down, with a sunstone pickaxe | 14 |
| Brine salt | Dig ore from about 6 m down, with a copper pickaxe | 1 |
| River pearl | Dig ore from about 10 m down, with a copper pickaxe | 9 |
| Prism | Dig ore from about 12 m down, with an iron pickaxe | 10 |
| Root amber | Dig ore from about 44 m down, with an iron pickaxe | 7 |
| Fossil | Rooms and chests | 5 |


### Bars and parts

| Item | Where it comes from | Sells for |
|---|---|---|
| Copper bar | Make it from 1 coal and 3 copper | 5 |
| Iron bar | Make it from 1 coal and 3 iron | 7 |
| Silver bar | Make it from 2 coal and 3 silver | 14 |
| Star bar | Make it from 4 coal, 3 star iron and 1 sunstone | 48 |
| Brick | Make 4 from 4 clay and 1 coal | not sold |
| Glass | Make 2 from 1 coal and 3 sand | 4 |
| Cog | Make 2 from 1 copper bar and 1 iron bar | 7 |
| Rail | Make 2 from 2 iron bars and 2 wood | not sold |
| Enamel panel | Make it from 2 copper bars and 1 brine salt | 14 |
| Lantern crate | Make it from 1 candle, 1 copper bar and 2 glass, or from 1 copper bar, 2 glass and 3 glowcaps | 15 |
| Copper fitting | The copper press makes them. Chests | 2 |
| Fiber | Cut bushes. Harvest flax. Chests | not sold |
| Bolt of cloth | Make it from 5 fiber, or from 2 wool | 6 |
| Dye | Make it from 4 berries, or from 3 glowcaps and 1 brine salt | not sold |
| Rope | Make it from 4 fiber | not sold |
| Candle | Make 2 from 1 fiber and 1 beeswax | 4 |
| Beeswax | From a beehive | not sold |
| Feather | From your duck | 3 |
| Wool | From your sheep | 4 |


### Off creatures

| Item | Where it comes from | Sells for |
|---|---|---|
| Hide | Off creatures with fur, feathers or scales | 3 |
| Carapace | Off creatures in shell, stone or iron | 4 |
| Essence | Off creatures that drift, grow or ooze | 5 |
| Great hide | From elders: one at rank 1, five at rank 9 | not sold |
| Great shell | From elders: one at rank 1, five at rank 9 | not sold |
| Great essence | From elders: one at rank 1, five at rank 9 | not sold |


### Boss trophies

| Item | Where it comes from | Sells for |
|---|---|---|
| Cracked horn | From any elder of rank 1 | not sold |
| River tooth | From any elder of rank 2 | not sold |
| Ember gland | From any elder of rank 3 | not sold |
| Frost plume | From any elder of rank 4 | not sold |
| Storm scale | From any elder of rank 5 | not sold |
| Glass eye | From any elder of rank 6 | not sold |
| Hollow crown | From any elder of rank 7 | not sold |
| Star marrow | From any elder of rank 8 | not sold |
| First heart | From any elder of rank 9 | not sold |


### Rare finds

| Item | Where it comes from | Sells for |
|---|---|---|
| Singing nail | Chests, pots and rooms of rank 1 | not sold |
| Drowned compass | Chests, pots and rooms of rank 2 | not sold |
| Coal that never cooled | Chests, pots and rooms of rank 3 | not sold |
| Snowflake in amber | Chests, pots and rooms of rank 4 | not sold |
| Bottled thunder | Chests, pots and rooms of rank 5 | not sold |
| Mirror that lies | Chests, pots and rooms of rank 6 | not sold |
| King's signet | Chests, pots and rooms of rank 7 | not sold |
| Fallen star seed | Chests, pots and rooms of rank 8 | not sold |
| The first root's ring | Chests, pots and rooms of rank 9 | not sold |


### Seeds and pips

| Item | Where it comes from | Sells for |
|---|---|---|
| Ring pear pip | Shake it off your own trees. Ivo sells it for 6 coins. Rooms and chests | 2 |
| Puff plum pip | Gifts, chests and events. Ivo sells it for 25 coins | not sold |
| Wick fig pip | Gifts, chests and events. Ivo sells it for 60 coins | not sold |
| Flax seed | Ivo sells it for 1 coin. Rooms and chests | not sold |
| Wheat seed | Ivo sells it for 2 coins | not sold |
| Berry cane | Ivo sells it for 3 coins | not sold |
| Pumpkin seed | Ivo sells it for 5 coins | not sold |
| Melon seed | Ivo sells it for 5 coins. Rooms and chests | not sold |


### Crops and farm goods

| Item | Where it comes from | Sells for |
|---|---|---|
| Night bean | Grow it in a garden bed. Chests | 1 |
| Wheat | Harvest wheat | 1 |
| Berries | Harvest berry | 1 |
| Pumpkin | Harvest pumpkin | 6 |
| Melon | Harvest melon. Chests | 4 |
| Glowcap | Grow it in a garden bed. Rooms and chests | 2 |
| Egg | From your hen. Ivo sells it for 4 coins | 2 |
| Milk | From your cow. Ivo sells it for 6 coins | 3 |
| Truffle | From your pig | 9 |
| Honey | From a beehive | 5 |
| Feed | Make 6 from 2 wheat, or from 3 fiber. Ivo sells it for 1 coin | not sold |


### Fish and bait

| Item | Where it comes from | Sells for |
|---|---|---|
| Minnow | Any water | 2 |
| Ribbon eel | Ponds and rivers, with luck | 7 |
| Lantern fry | The delta, fens, tidelands and night lands | 6 |
| Moonfish | After dark, with luck | 11 |
| Sand skate | Pools in glass, sand, rust and ember lands | 10 |
| Glasswing | Where they sleep underground, and from Nel | not sold |


### Food

| Item | Where it comes from | Sells for |
|---|---|---|
| Bread | Make it from 3 wheat | 4 |
| Grilled fish | Make it from 2 minnows and 1 brine salt | 6 |
| Omelette | Make it from 2 eggs and 1 glowcap | 6 |
| Pumpkin soup | Make it from 3 night beans, 1 milk and 1 pumpkin | 13 |
| Berry jam | Make it from 4 berries and 1 honey | 7 |
| Cheese | Make it from 2 milk and 1 brine salt | 8 |
| Pear pie | Make it from 1 egg, 4 ring pear pips and 3 wheat | 12 |
| Truffle stew | Make it from 3 night beans, 1 ribbon eel and 1 truffle | 22 |
| Lantern chowder | Make it from 2 night beans, 2 lantern fry and 1 milk | 16 |
| Moonfish supper | Make it from 2 berries, 1 moonfish and 1 brine salt | 18 |
| Skate and squash | Make it from 1 pumpkin and 1 sand skate | 18 |
| Honey cake | Make it from 2 eggs, 2 honey, 1 milk and 4 wheat | 20 |
| Root tonic | Make it from 4 glowcaps, 1 honey and 1 melon. Ivo sells it for 30 coins. Chests | not sold |
| Picnic basket | Make it from 4 berries, 2 bread and 4 fiber | not sold |


### Machines you set down

| Item | Where it comes from | Sells for |
|---|---|---|
| Stone crusher | Make it from 4 copper fittings, 6 iron and 30 stone | not sold |
| Brick oven | Make it from 16 bricks, 2 cogs and 3 iron bars | not sold |
| Cog cutter | Make it from 4 cogs, 6 copper fittings and 4 iron bars | not sold |
| Sawyer | Make it from 2 cogs, 2 iron bars and 20 wood | not sold |
| Eel trap | Make it from 1 iron bar, 2 rope and 12 wood | not sold |
| Snare | Make it from 4 hide, 2 iron bars and 3 rope | not sold |
| Relic tumbler | Make it from 1 root amber, 8 cogs, 4 glass and 4 silver bars | not sold |
| Kitchen hand | Make it from 10 bricks, 4 cogs, 2 glass and 2 iron bars | not sold |
| Market barrow | Make it from 2 bolt of cloth, 4 cogs, 4 copper bars and 20 wood | not sold |
| Steam engine | Make it from 20 bricks, 10 cogs, 10 iron bars and 2 enamel panels | not sold |


### Things you set down

| Item | Where it comes from | Sells for |
|---|---|---|
| Ladder | Make 6 from 2 wood | not sold |
| Torch | Make 5 from 1 coal and 1 wood. Chests | not sold |
| Plank step | Make 6 from 2 wood | not sold |
| Blast cap | Make 2 from 2 clay, 4 coal and 1 rope | not sold |
| Pear picker | Make it from 2 copper and 4 wood | not sold |
| Sprinkler | Make it from 4 copper and 2 fiber | not sold |
| Root drill | Make it from 8 copper, 6 stone and 6 wood | not sold |
| Small depot | Make it from 4 copper, 10 stone and 16 wood | not sold |
| Hut | Make it from 6 fiber, 12 stone and 24 wood | not sold |
| Garden bench | Make it from 1 copper fitting and 8 wood | not sold |
| Flower box | Make it from 2 clay, 1 flax seed and 4 wood | not sold |
| Banner | Make it from 1 bolt of cloth, 1 dye and 2 wood | not sold |
| Stone eel | Make it from 1 river pearl and 40 stone | not sold |
| Glass lamp | Make it from 1 candle, 2 glass and 1 iron bar | not sold |
| Topiary | Make it from 2 clay, 6 fiber and 4 wood | not sold |


### Keepsakes and special things

| Item | Where it comes from | Sells for |
|---|---|---|
| Coins | Sell what you grow, smelt and find | not sold |
| Relic | Elders have several, deep creatures one now and then, and charms melt into them | not sold |
| Charm | Chests, distant sites and events. Each one is rolled | not sold |
| Lost letter | Rooms near the surface. Take them to Nel | not sold |
| Twin stone | Make it from 6 copper, 3 glowcaps and 12 stone | not sold |
| Calling horn | Make it from 8 copper and 4 wood | not sold |
| Pear ash glaze | Make it from 3 ring pear pips and 10 wood | not sold |
| Salt glaze | Make it from 4 clay and 8 brine salt | not sold |
| Plum slip | Make it from 4 clay and 2 puff plum pips | not sold |
| Salt flower | Only in valleys begun before the world became random | not sold |
| Bath token | Only in valleys begun before the world became random | not sold |
| Old brass tag | Only in valleys begun before the world became random | not sold |
| Pear charm | Only in valleys begun before the world became random | not sold |
| Nel's photograph | Only in valleys begun before the world became random | not sold |
| Free cutting | Only in valleys begun before the world became random | not sold |
| Orr's sketch | A gift from Orr | not sold |
| Conductor's pin | Ride the night train | not sold |


## Recipes

126 of them.

<details><summary>Tools (15)</summary>

| Makes | From | What for |
|---|---|---|
| Copper pickaxe | 6 copper and 4 wood | Breaks brick and iron. Walls 4 thick |
| Iron pickaxe | 4 coal, 8 iron and 6 wood | Breaks deep rock and silver. Walls 6 thick |
| Silver pickaxe | 6 coal, 4 copper fittings and 8 silver | Breaks sunstone and slate. Walls 8 thick |
| Sunstone pickaxe | 2 root amber, 3 silver bars and 6 sunstones | Breaks star iron. Walls 10 thick |
| Star pickaxe | 2 prisms, 2 rope and 6 star bars | Walls 13 thick might as well be bread |
| Copper axe | 4 copper and 4 wood | Fells trees faster, more wood each |
| Iron axe | 3 coal, 6 iron and 4 wood | Two swings, twice the wood |
| Star axe | 4 star bars and 20 wood | One swing |
| Copper spear | 4 copper and 3 wood | Hits for 2, and reaches further |
| Iron sword | 3 coal, 7 iron and 2 wood | Hits for 4 |
| Silver sword | 3 copper fittings and 8 silver | Hits for 7 |
| Sunstone blade | 2 root amber, 3 silver bars and 6 sunstones | Hits for 12, and glows |
| Star blade | 3 prisms, 5 star bars and 4 sunstones | Hits for 20 |
| Fishing rod | 4 fiber and 6 wood | Fish the pond, the rivers and the pools |
| Silver rod | 1 river pearl, 2 rope and 2 silver bars | An easier catch, and bigger ones |

</details>


<details><summary>Gear (16)</summary>

| Makes | From | What for |
|---|---|---|
| Canvas backpack | 12 fiber and 4 wood | 18 slots, 40 to a slot |
| Stitched backpack | 3 bolt of cloth, 4 copper fittings and 1 rope | 24 slots, 60 to a slot |
| Framed backpack | 6 bolt of cloth, 3 iron bars and 6 wool | 32 slots, 99 to a slot |
| Bottomless backpack | 10 bolt of cloth, 4 river pearls and 2 star bars | 42 slots, 199 to a slot |
| Bark vest | 6 fiber and 10 wood | Two more hearts |
| Iron vest | 8 fiber and 10 iron | Four more hearts |
| Silver vest | 1 root amber, 10 fiber and 10 silver | Seven more hearts |
| Star mail | 6 bolt of cloth, 6 star bars and 8 wool | Eleven more hearts |
| Good boots | 6 fiber and 3 copper fittings | Run a third faster |
| Spring boots | 4 copper fittings, 6 glowcaps and 4 silver | Jump again in mid-air |
| Feather boots | 3 bolt of cloth, 10 feathers and 2 silver bars | Hold jump to glide |
| Bright lantern | 4 coal, 3 copper and 2 glowcaps | See half as far again |
| Sun lantern | 4 copper fittings and 2 sunstones | Twice the light |
| Prism lantern | 2 candles, 4 glass and 3 prisms | Shows ore through the rock around you |
| Twin stone | 6 copper, 3 glowcaps and 12 stone | Takes you to a friend's side |
| Calling horn | 8 copper and 4 wood | Brings friends to yours |

</details>


<details><summary>Build (11)</summary>

| Makes | From | What for |
|---|---|---|
| Depot shelves | 20 stone and 20 wood | The shared chest holds 120 of each thing |
| Depot storeroom | 8 copper fittings, 8 iron and 40 wood | Holds 250 of each |
| Depot warehouse | 24 bricks, 8 copper bars and 6 iron bars | Holds 500 of each |
| Grand store | 8 cogs, 12 glass and 8 silver bars | Holds 1000 of each |
| Rail vault | 6 enamel panels, 4 prisms and 6 star bars | Holds 2500 of each |
| Small depot | 4 copper, 10 stone and 16 wood | Build it anywhere: your stash, the shared chest and a bench |
| Hut | 6 fiber, 12 stone and 24 wood | Build it anywhere: sleep, change, walk between homes |
| Ladders | 2 wood | Six rungs' worth |
| Torches | 1 coal and 1 wood | Five |
| Plank steps | 2 wood | Six |
| Blast caps | 2 clay, 4 coal and 1 rope | Two. Break a wide ring of rock |

</details>


<details><summary>Machines (22)</summary>

| Makes | From | What for |
|---|---|---|
| Sorting arm | 3 copper and 4 wood | Packs the shared chest tighter, so it holds more |
| Copper press | 6 copper, 10 stone and 4 wood | Turns spare copper into fittings |
| Furnace | 8 clay, 6 coal and 24 stone | Opens the furnace: bars, brick and glass |
| Kitchen stove | 6 copper, 10 stone and 6 wood | Opens the stove: food that does you good |
| Loom | 6 fiber, 4 copper fittings and 20 wood | Opens the loom: cloth, rope and dye |
| Potter's kiln | 16 bricks, 8 clay and 2 iron bars | Opens the kiln: enamel, lanterns and glazes |
| Self-feeding hopper | 10 bricks, 2 cogs and 4 iron bars | Smelts spare copper by itself, and later the rest |
| Water loom | 4 cogs, 3 iron bars and 20 wood | Weaves spare fiber into cloth, and later more |
| Field hand | 6 copper fittings, 4 iron and 8 wood | Harvests and re-sows your garden beds |
| Pear picker | 2 copper and 4 wood | One tree's fruit, picked for you |
| Sprinkler | 4 copper and 2 fiber | Keeps a tree or the beds watered |
| Root drill | 8 copper, 6 stone and 6 wood | Set it by ore, and it mines it for you |
| Stone crusher | 4 copper fittings, 6 iron and 30 stone | Spare stone into sand, and finds in the rubble |
| Sawyer | 2 cogs, 2 iron bars and 20 wood | Fells wild trees near it for wood |
| Eel trap | 1 iron bar, 2 rope and 12 wood | Fishes by itself, beside water |
| Snare | 4 hide, 2 iron bars and 3 rope | Hide, carapace or essence, from a room below |
| Brick oven | 16 bricks, 2 cogs and 3 iron bars | Bakes spare clay and sand into brick and glass |
| Cog cutter | 4 cogs, 6 copper fittings and 4 iron bars | Cuts bars into cogs, and rails if you ask |
| Kitchen hand | 10 bricks, 4 cogs, 2 glass and 2 iron bars | Cooks one dish for you, over and over |
| Market barrow | 2 bolt of cloth, 4 cogs, 4 copper bars and 20 wood | Sells what the shared chest is nearly full of |
| Relic tumbler | 1 root amber, 8 cogs, 4 glass and 4 silver bars | Fossils and stone into relics, slowly |
| Steam engine | 20 bricks, 10 cogs, 10 iron bars and 2 enamel panels | Burns coal. Every other machine runs quicker |

</details>


<details><summary>Farm (9)</summary>

| Makes | From | What for |
|---|---|---|
| Coop | 4 fiber, 8 stone and 20 wood | Room for four hens or ducks |
| Bigger coop | 10 bricks, 2 glass and 40 wood | Room for eight |
| Barn | 4 iron, 20 stone and 40 wood | Room for three sheep, cows or pigs |
| Bigger barn | 24 bricks, 6 iron bars and 60 wood | Room for seven |
| Beehive | 4 fiber and 8 wood | Honey and wax every second morning |
| Three more hives | 4 glass, 4 beeswax and 24 wood | Four times the honey |
| Feed, from wheat | 2 wheat | Six measures for the trough |
| Feed, from fiber | 3 fiber | Four measures for the trough |
| Farmhand | 2 bolt of cloth, 4 cogs and 4 iron bars | Fills the trough and gathers from every animal |

</details>


<details><summary>Furnace (8)</summary>

| Makes | From | What for |
|---|---|---|
| Copper bar | 1 coal and 3 copper |  |
| Iron bar | 1 coal and 3 iron |  |
| Silver bar | 2 coal and 3 silver |  |
| Star bar | 4 coal, 3 star iron and 1 sunstone |  |
| Bricks | 4 clay and 1 coal | Four |
| Glass | 1 coal and 3 sand | Two sheets |
| Cogs | 1 copper bar and 1 iron bar | Two |
| Rails | 2 iron bars and 2 wood | Two lengths |

</details>


<details><summary>Kiln (6)</summary>

| Makes | From | What for |
|---|---|---|
| Enamel panel | 2 copper bars and 1 brine salt | For the bridge, and for show |
| Lantern crate | 1 candle, 1 copper bar and 2 glass | For the night service |
| Lantern crate, glowcap | 1 copper bar, 2 glass and 3 glowcaps | The same, without a beehive |
| Pear ash glaze | 3 ring pear pips and 10 wood | One of three |
| Salt glaze | 4 clay and 8 brine salt | One of three |
| Plum slip | 4 clay and 2 puff plum pips | One of three |

</details>


<details><summary>Loom (6)</summary>

| Makes | From | What for |
|---|---|---|
| Cloth, from fiber | 5 fiber |  |
| Cloth, from wool | 2 wool |  |
| Rope | 4 fiber |  |
| Dye, from berries | 4 berries |  |
| Dye, from glowcaps | 3 glowcaps and 1 brine salt |  |
| Candles | 1 fiber and 1 beeswax | Two |

</details>


<details><summary>Stove (14)</summary>

| Makes | From | What for |
|---|---|---|
| Bread | 3 wheat | Three hearts |
| Picnic basket | 4 berries, 2 bread and 4 fiber | Mends everybody beside you |
| Grilled fish | 2 minnows and 1 brine salt | Four hearts |
| Omelette | 2 eggs and 1 glowcap | Four hearts |
| Cheese | 2 milk and 1 brine salt | Four hearts |
| Berry jam | 4 berries and 1 honey | Two hearts, and quick feet |
| Pumpkin soup | 3 night beans, 1 milk and 1 pumpkin | Five hearts, and quick digging |
| Pear pie | 1 egg, 4 ring pear pips and 3 wheat | Six hearts |
| Truffle stew | 3 night beans, 1 ribbon eel and 1 truffle | Eight hearts, and a stronger arm |
| Lantern chowder | 2 night beans, 2 lantern fry and 1 milk | Five hearts, and a longer light |
| Moonfish supper | 2 berries, 1 moonfish and 1 brine salt | Seven hearts, and better luck |
| Skate and squash | 1 pumpkin and 1 sand skate | Seven hearts, and a thicker skin |
| Honey cake | 2 eggs, 2 honey, 1 milk and 4 wheat | All hearts. Everybody likes it |
| Root tonic | 4 glowcaps, 1 honey and 1 melon | All hearts, at once |

</details>


<details><summary>Garden (6)</summary>

| Makes | From | What for |
|---|---|---|
| Garden bench | 1 copper fitting and 8 wood | Sit on it, and it mends you |
| Flower box | 2 clay, 1 flax seed and 4 wood | Beds grow 2% quicker for each, up to ten |
| Banner | 1 bolt of cloth, 1 dye and 2 wood | The market pays 1% more for each, up to ten |
| Glass lamp | 1 candle, 2 glass and 1 iron bar | Machines run 1% quicker for each, up to ten |
| Topiary | 2 clay, 6 fiber and 4 wood | Bushes give 3% more fiber for each, up to ten |
| Stone eel | 1 river pearl and 40 stone | 2 in 100 more fish in pairs for each, up to ten |

</details>


<details><summary>More gear (13)</summary>

| Makes | From | What for |
|---|---|---|
| Helmet | 4 fiber and 8 iron | Knocks land softer the better it is |
| Gloves | 3 copper and 10 fiber | Climb quicker |
| Cloak | 2 coal and 16 fiber | Longer to get away after a knock |
| Belt | 8 fiber and 2 copper fittings | More room on you |
| Ring | 1 root amber and 2 copper bars | A little more luck, with everything |
| Amulet | 4 glowcaps and 4 silver | Mends you, slowly, by itself |
| Shield | 4 iron and 16 wood | Turns a blow aside now and then |
| Slingshot | 6 fiber and 6 wood | Throws stones. You aim it |
| Watering can | 8 copper | More from every bed you harvest |
| Sickle | 4 iron and 4 wood | More fiber and seeds from bushes |
| Trowel | 3 iron and 3 wood | Trees you plant start further along |
| Compass | 4 copper, 1 glass and 1 iron | Chests glint through the rock |
| Merchant's purse | 4 copper and 8 fiber | Better prices, and more sales a day |

</details>


## Furniture and treasure

450 pieces × 20 materials × 24 colours × 10 finishes = 2,160,000.

<details><summary>For the floor (228)</summary>

Abacus, Altar, Amphora, Angel statue, Anvil, Armchair, Armillary, Bamboo, Bar stool, Barrel, Barrel chair, Basket, Bathtub, Bean poles, Beanbag, Bed, Bedroll, Bellows, Bench, Bicycle, Billiard table, Bird bath, Birdcage, Blackboard, Bookcase, Buffer stop, Bunk bed, Bust, Butter churn, Cactus, Cairn, Camp chair, Card table, Cat statue, Catapult, Cello, Chair, Chaise longue, Chess table, Chest of drawers, Chopping block, Coal bunker, Coat stand, Copper still, Coral, Corner shelf, Cot, Cradle, Crate, Daybed, Deckchair, Dining car table, Diving suit, Dog house, Doll's house, Dragon statue, Driftwood, Driving wheel, Drop-leaf table, Drum, Easel, Figurehead, Filing cabinet, Flower cart, Flower pot, Flytrap, Folding screen, Footstool, Fountain, Four-poster bed, Garden arch, Garden fence, Garden gnome, Garden swing, Garden urn, Gargoyle, Glass cabinet, Glass table, Globe, Gong, Gramophone, Grindstone, Hammock, Hamper, Harp, Hat boxes, Headstone, Herb planter, High chair, High-backed chair, Horse head, Ice box, Ice cream cart, Iron gate, Ivy pillar, Jukebox, Ladder shelf, Lavender, Leaping fish, Lectern, Letter box, Lily bowl, Little carousel, Little tent, Little tree, Locker, Log seat, Long clock, Long-faced stone, Loom, Loveseat, Luggage trolley, Lute, Mangle, Maypole, Microscope, Milk churn, Moss ball, Nest bed, Night stand, Obelisk, Old anchor, Orange tree, Orrery, Owl statue, Pantry, Parasol, Pew, Piano stool, Picnic table, Pillar, Pinball table, Pipe organ, Plate camera, Plate dresser, Platform bench, Plinth, Points levers, Potted fern, Potted palm, Potter's wheel, Printing press, Pumpkins, Puppet theatre, Rocking chair, Rocking horse, Rose bush, Round table, Rowing boat, Rug, Rune stone, Sacks, Safe, Sandcastle, Scarecrow, See-saw, Sewing machine, Shelf, Ship's cannon, Ship's wheel, Shop counter, Shop scales, Side table, Signal arm, Signpost, Sink, Skittles, Sled, Sleeping berth, Sleigh bed, Snake plant, Snow figure, Sofa, Sphinx, Spindle chair, Spinning wheel, Standing mirror, Step ladder, Stone hand, Stone lion, Stone turtle, Stool, Straw hive, Strongbox, Suit of armour, Suitcases, Sundial, Sunflowers, Table, Teaching skeleton, Telephone box, Telescope, Throne, Ticket booth, Ticket machine, Tiered fountain, Toadstool seat, Tool box, Topiary, Totem, Toy windmill, Train set, Travelling trunk, Tulips, Turnstile, Typewriter, Umbrella stand, Upright piano, Urn, Vanity, Vase, Wardrobe, Washstand, Washtub, Water crane, Water pump, Weather vane, Wheat sheaf, Wheelbarrow, Wine press, Wine rack, Wing chair, Wishing well, Woodpile, Work table, Workbench, Writing desk, Xylophone

</details>


<details><summary>Gives light (52)</summary>

Aquarium, Bakers' Cross lamp, Ballroom lamp, Beacon, Boiler, Brazier, Bread oven, Campfire, Candelabra, Cauldron, Chandelier stand, Claybank lamp, Crystal cluster, Dragon lamp, Fairy lights, Firefly cage, Fireplace, Gas lamp, Glasshouse lamp, Glow jar, Grinning pumpkin, Hollowroot lamp, Incense burner, Jellyfish lamp, Lamp post, Lantern Halt lamp, Lava lamp, Long Water lamp, Mirror ball, Model lighthouse, Moon lamp, Mushroom log, Neon sign, Oil lamp, Paper lantern, Samovar, Seedling Road lamp, Small kiln, Spotlight, Standing lamp, Star Stair lamp, Star lamp, Storm lantern, Stove, Sun lamp, Table lamp, Tall candle, Tea lights, Terrarium, The Last Stop's lamp, Torch stand, Tulip lamp

</details>


<details><summary>For the wall (41)</summary>

Antlers, Banner, Barometer, Calendar, Carriage window, Cat portrait, Coat hooks, Crossed oars, Crossed swords, Cuckoo clock, Dartboard, Framed map, Headboard, Horseshoe, Hung guitar, Key rack, Landscape, Little anchor, Modern painting, Mounted head, Painted plates, Painted tiles, Painted window, Paper fan, Paper garland, Pinned butterflies, Portrait, Round mirror, Sampler, Seascape, Spice rack, Station clock, Station sign, Still life, Tapestry, Timetable, Wall clock, Wall masks, Wall shelf, Wall sun, Wreath

</details>


<details><summary>Treasure (129)</summary>

| Treasure | Label |
|---|---|
| Accordion | It breathes when nobody is playing. |
| Ammonite | Went round and round, and stopped here. |
| Amulet | Wards off whatever has not turned up. |
| Arrowhead | It missed. |
| Astrolabe | The stars it knows have all moved house. |
| Bagpipes | Bury it deeper. |
| Bird's nest | Three eggs, and no sign of the owner. |
| Boomerang | This is the third time it has been found. |
| Bracelet | Nine charms and a tooth. |
| Brass lamp | Rubbed smooth. All three are spent. |
| Brooch | The beetle was asked first. |
| Cake stand | Happy birthday to somebody, long ago. |
| Cameo | She was much taller in life. |
| Cheese dome | The cheese has asked not to be disturbed. |
| Chess knight | Two forward, one across, and gone. |
| Clay tablet | It is a shopping list. |
| Clockwork bird | Sings when it thinks you've gone. |
| Coin purse | Heavier than it looks, and it looks heavy. |
| Compass | It points at what it wants. |
| Crown | The kingdom went first. |
| Cut stone | Cut by somebody who hated corners. |
| Dagger | Only ever used on cake. |
| Decanter | Whatever was in it left by itself. |
| Diary | Rain most days. Then a page torn out. |
| Dice | They come up six. They always come up six. |
| Dominoes | One push away from a good afternoon. |
| Dreamcatcher | Mostly catches moths. |
| Drinking horn | Hold it upright. Learned the hard way. |
| Egg | Nothing has hatched. Nothing has not hatched. |
| Fancy candle | It has never got any shorter. |
| Flute | Cut from a reed that never stopped talking. |
| Fly in amber | Still annoyed. |
| Folding fan | It repeats what it hears. |
| Four-leaf clover | Lucky for you. Less so for the clover. |
| Gauntlet | The other one is still holding something. |
| Geode | Dull outside. Don't judge. |
| Glass slipper | She has the other one, and no regrets. |
| Goblet | Holds a pint and a grudge. |
| Golden acorn | Plant it if you can bear to. |
| Great cog | Somewhere, something has stopped. |
| Great feather | You would rather not meet the rest of it. |
| Great key | Nine doors tried so far. |
| Guard's cap | It still expects to be saluted. |
| Guard's whistle | Everybody in the room will look up. Even now. |
| Hand bell | Rings once, to be polite. |
| Hand mirror | Prefers its own reflection. |
| Harmonica | Tastes of trains. |
| Heart stone | Warm. Always a little warm. |
| Helmet | The dent was the last owner's idea. |
| Hip flask | Took a bullet, or was dropped. |
| Honey pot | The bear wants it back. |
| Hourglass | It runs a little slow, and is not sorry. |
| Idol | It was smiling before you came in. |
| Ingot | Stamped by a mint that denies it. |
| Ink and quill | Dry since the last apology. |
| Jack-in-the-box | Turn the handle. Go on. |
| Jug | The face changes with what you pour. |
| Kaleidoscope | It never shows the same thing. It checked. |
| Left glove | The right one is still looking for it. |
| Little night engine | Wind it up and it goes ten stops. |
| Locket | The picture inside looks like you. |
| Magnifying glass | Everything is a clue if you hold it close. |
| Maracas | Seeds, probably. |
| Marbles | Somebody lost these, and it explains a lot. |
| Mask | Worn once a year, by whoever loses. |
| Medal | For bravery, or for turning up. |
| Meteorite | It made a wish on you. |
| Music box | Four bars, then it forgets. |
| Nautilus | A house with a spare room for every year. |
| Necklace | One bead for every quarrel. |
| Nesting dolls | The smallest one is very cross. |
| Nutcracker | Disapproves of nuts. |
| Ocarina | Three notes, and the birds object. |
| Old book | The lock is on the inside. |
| Old coins | Nobody on them is king any more. |
| Orb | It blinks when you do. |
| Pan pipes | The goats still come. |
| Paper kite | Flown underground once. Once. |
| Pearl oyster | The oyster would like it noted that this took years. |
| Perfume | Smells like a day you have nearly forgotten. |
| Photograph | Everyone is smiling except the one on the left. |
| Pine cone | Fell off a silver tree. There was only one. |
| Playing cards | The fifth ace is worth a look. |
| Pocket watch | Right twice a day and proud of it. |
| Postcards | The weather was lovely and so were you. |
| Potion | Smells of blue. |
| Prism | Keeps seven colours. Shares them at noon. |
| Puppet | Its strings go up further than they should. |
| Rag doll | One button short of a face. |
| Ring | It fits everybody, which is worrying. |
| Rune stones | They say yes. They say yes to everything. |
| Scarab | It has moved since yesterday. |
| Sceptre | Point it at people. They hate that. |
| Scroll | The seal says open last. |
| Sea horse | No rider was ever that small. |
| Sea shell | Hold it to your ear. It is listening too. |
| Seal and wax | Makes anything official. Anything. |
| Sextant | Measures how lost you are. |
| Ship in a bottle | The crew would like a word. |
| Silver spoon | Stirred something enormous. |
| Skull | Somebody's best idea was in here. |
| Snow globe | It is always the same Tuesday in there. |
| Specimen jar | The label has been crossed out twice. |
| Spectacles | Through them, everybody looks like a student. |
| Spinning top | It has been spinning since before the room was dug. |
| Spyglass | Shows what is there, only later. |
| Stack of plates | Eleven. Do not ask about the twelfth. |
| Starfish | Let go at last. |
| Stone axe | Older than handles have any right to be. |
| Stone fish | Late for something, two million years ago. |
| Straw doll | Nobody you know. Probably. |
| Sweet jar | One left. There is always one left. |
| Tambourine | Impossible to put down quietly. |
| Teacup | The tea leaves say: more tea. |
| Teapot | It pours without a drip. Guard it with your life. |
| Teddy bear | Saw everything, with the one eye. |
| Tiara | For balls, weddings and digging. |
| Ticket punch | The holes are star-shaped. Nobody ever noticed. |
| Tin duck | Unsinkable. Tested on purpose. |
| Tin man | Wind him and he walks to the door. |
| Top hat | Do not put your hand in. The rabbit has been through a lot. |
| Torn map | The other half has the treasure on it. |
| Toy boat | Captain of the bath, retired. |
| Toy train | Four minutes late, for ever. |
| Trilobite | Everybody's great-great-uncle. |
| Unused ticket | Not valid on weekdays. Not valid on any other day. |
| Violin | Second, third and first have never been found. |
| Wishbone | The bigger half won. |
| Yo-yo | Comes back, eventually. |

</details>


## Orchard and farm

| Tree | What its roots do |
|---|---|
| Wick fig | Ore grows back in its walls every morning |
| Ring pear | Its roots find buried rooms |
| Puff plum | A rising breath fills its tunnels; hold jump to float up |


| Crop | You get | Takes, dry | Best season |
|---|---|---|---|
| Bean | 3 night beans | 1.2 min | Summer |
| Berry | 5 berries and 1 berry cane | 1.5 min | Spring |
| Flax | 3 fiber and 1 flax seed | 1.0 min | Spring |
| Glowcap | 3 glowcaps | 1.6 min | Winter |
| Melon | 2 melons and 1 melon seed | 2.5 min | Summer |
| Pumpkin | 2 pumpkins and 1 pumpkin seed | 2.8 min | Autumn |
| Wheat | 4 wheat and 1 wheat seed | 1.3 min | Autumn |


| Animal | Price | Gives |
|---|---|---|
| Cow | 40 | Milk |
| Duck | 14 | Feather |
| Hen | 8 | Egg |
| Pig | 30 | Truffle |
| Sheep | 22 | Wool |


| Fish | Where |
|---|---|
| Minnow | Any water |
| Ribbon eel | Ponds and rivers, with luck |
| Lantern fry | The delta, fens, tidelands and night lands |
| Moonfish | After dark, with luck |
| Sand skate | Pools in glass, sand, rust and ember lands |


## People, goals and events

| Who | Job | Likes |
|---|---|---|
| Bram | Night baker | wheat, egg, milk, candle, honey cake |
| Ivo | Conductor | cog, truffle stew, bread, lantern crate, old brass tag |
| May | Potter | clay, brine salt, cheese, berry jam, banner |
| Nel | Postwoman | ribbon eel, glasswing, pear pie, honey, lost letter |
| Orr | Glazier | glass, prism, pumpkin soup, river pearl, dye |
| Sella | Seed keeper | puff plum pip, wick fig pip, berries, pumpkin, glowcap |


<details><summary>33 story goals</summary>

1. Say hello to Nel by the farm path
2. Plant the pip in any patch of turned soil
3. Water the new tree
4. Jump into the old tree's hollow trunk
5. Swing your pickaxe at the rock, and look for ore
6. Open the rail chest by the depot. Your tools are in it
7. Make something at the crafting bench
8. Make a canvas backpack on the Gear page
9. Improve your seeds at the seed bench
10. Set a pear picker on a tree, so its pears look after themselves
11. Make a root drill, and set it by ore. It mines for you
12. Build shelves for the depot. It only holds so much
13. Say hello along Orchard Street, east past the coach
14. Build a coop or a barn, and bring home an animal
15. Build a furnace and smelt something
16. Gear a machine up a step: stand by it, or ask at the crafting bench
17. Help Ivo bring back the night service. He is at the home stop
18. Fell a tree and plant a better seed on its old roots
19. Send a root below 80 metres
20. Mend the gorge bridge at the far east end
21. Make a fishing rod and land something
22. Host a Sunday supper at the coach
23. Settle what sleeps under the old kiln in the delta
24. Walk past the glass desert. Nobody knows what is there
25. Take something you carry past what the bench can make, at the forge
26. Raise steam: build a steam engine, and every machine runs quicker
27. Wake an elder in a deep room, and beat it
28. Bring up star iron from below 200 metres
29. Breed seeds strong enough to reach the heart of the orchard
30. Bring something you carry to tier 25
31. Ride the night train to the end of the line
32. And then to tier 50
33. Hang copper lanterns along the path

</details>


<details><summary>94 world events</summary>

- Rain, all the way from the hills. Everything is watered.
- A storm is rolling in. Wood is coming down everywhere.
- It's snowing, whatever the calendar says.
- Fog so thick you could spread it. The fish are bold in it.
- The fireflies are out early, and there are far too many.
- Green light over the hills. The roots can feel it.
- Stars are falling. Some of them are landing.
- The sun has gone out. Ivo says it does that.
- It's hot enough to bake bread on the depot roof. Bram has.
- A big wind. Fruit everywhere.
- Warm rain. You can hear things growing.
- A hard frost, and every window has a garden on it. Orr is beside himself.
- Every tree in the valley has flowered at once.
- Fine ash on the wind, from somewhere further out. Sella says it's the best thing that could happen to soil.
- The moon's so low tonight you could leave a cup on it.
- The ground shook. Something has come open down there.
- A long, slow shudder. Two places that were shut aren't any more.
- Some old walls have closed up again overnight.
- The rock is sweating ore.
- Fresh ore has pushed through where the old ore was.
- The roots are running like water.
- Everything underground has gone very quiet.
- Something has woken everything up down there.
- The mites are swarming. Mind your ankles. Mind your pockets, too: they hoard.
- All the bells underground rang at once. Nobody was near them.
- Warm air is rising out of every trunk.
- Glasswings, thousands, all heading east.
- Moles have been at the garden. They've left you things.
- A trader with a very tall hat is at the home stop. Today only.
- The tinker's here, with a cart full of cogs and bad jokes.
- Someone who won't give a name is selling something from under a blanket.
- An auction at the coach stop. Everything must go.
- Word from down the line: they'll pay triple for some item or other.
- There isn't a single one of some item left in three valleys. Prices have gone silly.
- Everybody's buying. The market crate is paying half as much again.
- There's a wedding two valleys over, and they need food. Anything edible sells double.
- A whole sack of old letters has washed up at the gorge.
- A parcel with no address. It's been sent round the valley twice. You may as well have it.
- The post has found forty years of undelivered parcels.
- Somebody's great-aunt has left you something. You never met her. She'd heard about the trees.
- Somebody has dropped something shiny along the path.
- A picnic's been abandoned by the path. Wasps, probably.
- There's a hole in somebody's pocket, and it goes a long way.
- Geese went over, low and arguing. Feathers all along the path.
- A handcart has come apart on the hill. Bits of it are still rolling.
- A balloon has come down in the meadow. Nobody in it. Lovely cloth.
- Somebody's kite is in the old ring pear. You can have it, they said, and sent more string.
- Something enormous turned over under the delta. The river's full of pearls.
- Lanterns on Orchard Street, and nobody can remember what for.
- It's one of the neighbours's birthday. They'd like it if you came.
- One of the neighbours has fallen out with the baker over a scone. Everybody's being extra nice to you instead.
- One of the neighbours has written a song about you. It's got nine verses.
- One of the neighbours was poorly. They're better now, and they're giving things away.
- The choir's practising in the tram stop. It carries.
- One of the neighbours has painted the depot. It's a very good depot.
- Bram has invented a loaf with a hole all the way through.
- Sella has been sorting her drawers. There were extras.
- A bird has dropped a pip by your door. It isn't a pear.
- May's kiln came out perfect, for once. She's made far too many bricks.
- Orr has decided everyone needs more windows.
- A crate of rails was behind the coach all along. Ivo says he knew.
- A railway inspector has been, and was very impressed, and left a deposit.
- The machines at the depot have got the giggles. They're going twice as fast.
- Somebody has oiled everything. Everything.
- The hens are showing off.
- A shearing contest in the next valley. They've sent you the losing fleeces.
- The bees have found something wonderful, and won't say where.
- Every pig in the valley sat down at the same moment, on the same spot.
- The animals are in a very good mood. Nobody knows what happened.
- The milk train ran. There's no milk train.
- The river's silver with fish.
- The eels are running. Nel has taken the day off.
- You've found a four-leaf clover. Then another. Then rather a lot.
- It's one of those days when your legs do it by themselves.
- The rock's gone soft. It won't last.
- Your hands are very steady today. You hit harder for it.
- Everybody has agreed it's Sunday. Bram's brought a pie.
- Somebody underground is knocking. You knock back. They leave you something.
- An engine whistle, under the ground, going away.
- A library book has come back, ninety years late, with the fine paid in amber.
- There's a comet. It has two tails and it's in no hurry.
- Two moons. Don't look at the second one for long.
- For a moment, nothing in the valley makes a sound. Then everything goes on.
- Footprints across the desert, each as long as the coach. Whoever it was dropped something.
- The deep is ringing like a glass. The star iron's loosening.
- The tide in the roots has turned, and it's left old things behind.
- Somebody's lit every lamp in the valley, in daylight. The moths are confused.
- A person with a clipboard has counted all the trees. You win.
- The scarecrow from the next farm has walked over. It's brought its own hat.
- Somebody left a pair of boots by your door, exactly your size, and won't own up.
- Meltwater. The gorge is roaring and the sand's as clean as sugar.
- Jackdaws have been in and out of the depot all morning. They took nothing. They left buttons.
- Every child in the valley is playing the same game, and nobody taught it to them.
- You all had the same dream. In it, the trees were taller.

</details>


## How this was counted

Every number here comes from version 0.9.8 of the game, counted by a program that runs the game's own code. When the game changes, the same program writes this page again.
- Counted: bosses, creatures, items, recipes, rooms' names and kinds, biomes, gear costs, events. These are exact.
- Measured: what a room holds and how far apart rooms lie (42,235 rooms in eight valleys), how fast roots find a room (132 trees), and how many places you visit before you have seen everything (five valleys played out with the game's own dice).
- Worked out: perfect play uses the game's own timings, such as 0.28 s for a swing, 3.1 s for a night's sleep and 2 to 5.5 s for a fish to bite. Its first step, 15 minutes to reach star iron, is an estimate.
- Estimated: the seconds for a skilled rush and for taking your time are our guess at how people play. So are the 15 and 36 hours to the end of the story. Nobody has raced it yet.
