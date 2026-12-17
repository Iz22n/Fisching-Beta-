# Fisching (Beta II) — HTML/JavaScript version

This is a rewrite of the Scratch game Fisching in plain HTML, CSS and JavaScript. It's based on the **dev version** ([project 1310138169](https://scratch.mit.edu/projects/1310138169/)), which builds on the public [Fisching (Beta II)](https://scratch.mit.edu/projects/1289157199/). It uses the original art and sound and has no libraries and no build step.

## Playing it

- Double-click `index.html` to open it in Chrome, Edge, Firefox or Safari.
- You can also upload the whole folder to a web host such as GitHub Pages, Netlify or itch.io (as an HTML game).

The **green flag** in the top bar works like Scratch's green flag. It's also how you leave the Player Stats screen, just like the art says. Your progress **saves automatically** in your browser. "Start new save" wipes it.

## What's in the folder

| File | What it does |
|---|---|
| `index.html` | The page: top bar, stage canvas, "click to play" screen |
| `css/style.css` | Page layout and the Scratch-style variable/list boxes |
| `js/engine.js` | A small Scratch-like engine with sprites, costumes, layers, ghost/brightness effects, `when I receive` scripts, `wait`/`glide`/`forever`, clones, sounds and monitors |
| `js/game.js` | **The game itself.** It has one section per Scratch sprite, and broadcasts keep their Scratch names (`'Game start'`, `'shop'`, `'Map'`…) |
| `js/progression.js` | **Progression numbers:** resilience upgrades (names, prices), XP curve, XP per place, the XP level each place needs |
| `js/fish-pools.js` | The catch tables for every place (the "Fish chance pool" blocks) |
| `js/admin.js` | The developer admin panel (hidden from players, see "Admin panel") |
| `js/assets.js` | List of every costume and sound, plus where each sprite starts (generated from the Scratch file) |
| `js/hitmasks.js` | Click shapes for buttons so clicks are pixel-perfect like Scratch (generated) |
| `assets/` | Backdrops, costumes and sounds from the Scratch project |
| `tools/build_hitmasks.py` | Rebuilds `hitmasks.js`. You only need it if you change a button's costume (see below) |

### How the Scratch sprites map to the code

| Scratch sprite | In `game.js` |
|---|---|
| Stage | `stage` (music, day/night, levelling up) |
| Sprite1 | `S.fisher` (the cat with the rod) |
| pixil-frame-0 (1) | `S.boat` |
| Sprite3 | `S.castButton` |
| Fish | `S.fishCard` |
| Sprite13 | `S.biteAlert` (the "!") |
| Sprite17 | `S.crabTrapButton` |
| Sprite7 | `S.sellButton` |
| Sprite4 / white box | `S.inventoryButton` / `S.whiteBox` |
| Sprite8 | `S.newSaveButton` |
| Sprite16 / Sprite18 | `S.dollarSign` / `S.moneyDigits` |
| Sprite5 / Sprite6 | `S.titleLogo` / `S.startButton` |
| Sprite11 / Sprite12 / Sprite14 | `S.shopButton` / `S.shopPanel` / `S.shopBackButton` |
| Sprite15, Sprite19, Bait Upgrade, Fishing Gear | `S.inventoryUpgrade`, `S.rodUpgrade`, `S.baitUpgrade`, `S.crabCageUpgrade` |
| Resillience Upgrade | `S.resilienceUpgrade` |
| Sprite39 / Sprite9 / text generators | `S.menuButton` / `S.statsPanel` / `S.letters` |
| Sprite21, Sprite22, Sprite23 | `S.chooseAreaButton`, `S.mapBackButton`, `S.mapImage` |
| download (4), Sprite20, Sprite10, Sprite29 | `S.mapPineShoals`, `S.mapFridgidExpanse`, `S.mapGrandCoralRidge`, `S.mapAtlantisButton` |
| Sprite30–Sprite34 | `S.atlantisLevel1Button` … `S.atlantisLevel5Lock` |
| Sprite24 / Sprite25 | `S.coralCaveArrow` / `S.returnToSurfaceArrow` |
| Location title card, Sprite2, Sprite40 | `S.locationCard`, `S.nightBanner`, `S.levelUpBanner` |
| Button3 | `S.aquariumButton` (shown locked, like in Scratch) |

## Making changes

- **Add or change a fish:** edit `js/fish-pools.js`. The top of that file explains each setting. A fish's `fish:` name must match a costume of `fishCard` in `js/assets.js`, so add new card art to `assets/costumes/fishCard/` and list it there.
- **The Temple of the Leviathan (Atlantis Level 5) fills itself.** Add a fish to any of Atlantis Levels 1–4 and it can be caught in the Temple too. You don't list it twice.
- **Resilience upgrades, XP curve, XP per place, level needed for each place:** all in `js/progression.js`.
- **Shop prices:** see the "shop" section of `js/game.js`. For example, `game.state.money > 499` and `money -= 500`, or `CRAB_CAGE_PRICE`.
- **Starting values for a new save:** see `newSave()` at the top of `js/game.js`.
- **Changed a button's costume?** Clicks use precomputed shapes when you open the file directly. Run `python tools/build_hitmasks.py .` (needs Python and Playwright) to update them. Or play the game from a local web server, which works out the shapes automatically. A costume in `js/assets.js` can have `"hitAlpha"` (0–255): only pixels more solid than that count for clicks and hovering. Beast Hunter uses 240, so its see-through purple glow doesn't count.

## Admin panel

A panel for testing, hidden from players.

- **Turn it on** by opening the game once with `?dev` at the end of the address, for example `index.html?dev`. Your browser remembers it, so after that the normal address works too.
- **Open it** with the faint wrench in the top bar, next to the full-screen button, or press the `` ` `` key. Esc or the × closes it.
- **What it does:**
  - **Location:** go to any place, skipping locks.
  - **Money** and **Level:** set them to any number. Setting the level resets XP to 0.
  - **Resilience:** set it to any level from 0 to 16 (15 is Beast Hunter, 16 is Tide Master). Reopen the shop to see the right button.
  - **Luck:** set Bait Upgrades (0–10; 10 turns on the maxed-luck rule) and an extra luck multiplier on top (×1 is normal). It shows how much more likely rare fish are than on a new save.
  - **Guarantee my next catch:** pick any fish from any place. Your next cast (or crab trap) catches it, then catches go back to normal.
  - **Atlantis progress:** set how many fish you've caught in each Atlantis layer, mark the Sanctum legendaries as caught, and give or remove Poseidon's blessing.
- **Turn it off** by opening the game with `?dev=off`.
- **For a public copy**, you can leave it in, since players won't know about `?dev`. To remove it completely, delete the `<script src="js/admin.js">` line in `index.html`. Like any browser game, a player who digs into the code or the saved data can still change their own save.

## Poseidon's blessing

- **Where:** once you've caught 430 fish in the Sanctum (Atlantis Level 4), a charm appears in Atlantis Level 1, by the road to the Temple. It sits behind the Sell and Start new save buttons so they still work, and glows when you point at it.
- **Buying it:** clicking the charm opens a menu with the price and what you gain. **Purchase** needs $540,000, plus both of the Sanctum's legendary fish (Kelp Dragon and Sanguine Snapper) caught *in the Sanctum*. Without enough money the button shows "Not enough" for a moment; without the legendaries a note says which ones are missing. **Decline** closes the menu. While it's open, the fishing buttons step aside.
- **What it gives:** x1.5 luck, x1.3 XP, and casts that take half as long (the casting animation, the wait for the bite and the "!"; the "You caught" card still shows for the usual time). It also gives light in dark places and pressure resistance, which don't do anything yet (`seesInTheDark()` and `pressureResistant()` in `js/progression.js` are ready for when those places exist). It's also one of the two things the Temple needs.
- **Changing it:** everything is in `POSEIDONS_BLESSING` in `js/progression.js`. The price is also written on the menu's picture (`assets/costumes/blessingMenu/menu.png`), so update that too if you change it.
- **The price ($540,000):** matches what a typical player has when they reach 430 Sanctum fish (simulated, selling at 75%: about $544,000 for players who bought the Bait Upgrades after Behemoth), so they can usually buy it straight away. Players who've only bought resilience have about $400,000, so they fish roughly 1 h 25 min more in the Sanctum first.

## The Bathyl core (Leviathan story)

A charm that can only be caught in the Temple of the Leviathan (Atlantis Level 5). It's the first piece of the Leviathan story.

- **Odds:** it rolls on its own before every other fish (even the Leviathan's heralds), so the other fish don't change it. It starts at **1 in 480**. Every catch you make in a row in the Temple makes the next cast one step better: 1 in 479, 1 in 478, and so on. It can never get better than **1 in 50**.
- **Luck:** only Bait Upgrades and luck from charms (Poseidon's blessing, ×1.5) work on it, multiplying on top of the streak. Resilience luck (Ocean's Blessing and the resilience bonus) and the admin panel's luck boost don't. Everyone in the Temple has the blessing, so it really starts at 1 in 320 (about 194 catches on average); with all 10 Bait Upgrades too it starts at 1 in 160 (about 121 catches). The code is `charmAndBaitLuck()` in `js/progression.js`.
- **The streak** (`bathylCoreStreak` in the save) goes back to 0 when you catch the Bathyl core, or when you catch anything anywhere else (crab traps included). Just travelling doesn't break it, and it's kept when you close the game.
- **Your first one** shows its card, puts "Bathyl core" in the Rare list and sets **`game.state.bathylCoreCaught = true`**, which stays true for good, ready for the next part of the story. That one is a charm: it's worth nothing and doesn't use an inventory slot.
- **Every one after that** is a normal catch: it goes in your inventory (and the Rare list) and adds **$25,000** to Sell Price, ×1.5 with Ocean's Blessing like every fish ($37,500), so it sells for $28,125. That makes it the Temple's biggest single earner, about 40–47% of its money.
- Every Bathyl core gives XP like a 1-in-480 fish (×11).
- **To change it:** `BATHYL_CORE` in `js/fish-pools.js` (`chance` is where it starts, `step` is how much each catch in a row helps, `minChance` is the best it can get, `repeatPrice` is what the second and later ones are worth).
- **Admin panel:** the "Leviathan story" section shows whether you have it, your Temple streak and the odds on your next Temple cast, with Give and Remove buttons. "Guarantee my next catch" in the Temple lists it too.

## The Leviathan's heralds (Leviathan story)

Each of Atlantis Levels 1–4 has its own Leviathan's herald, all 1 in 100 at normal luck (luck works on them like on other fish):

| Layer | Herald | Sell Price | Also in the Temple? |
|---|---|---|---|
| Atlantis 1 (Blue Bastion) | Coral Leviathan's herald | $300 | no |
| Atlantis 2 (Ocean Palace) | Royal Leviathan's herald | $700 | no |
| Atlantis 3 (Kelp Garden) | Kelp Leviathan's herald | $20,000 | no |
| Atlantis 4 (Sanctum) | Leviathan's herald | $10,000 | yes (1 in 83 there), but one caught there doesn't count toward the summon |

- **They only bite once you've caught the Bathyl core** (`bathylCoreCaught`). Before that they're never caught, whatever your luck.
- **Summoning the Leviathan:** catch one of each of the four heralds and the boss fight starts (see "The Leviathan boss fight"). Catching the same herald twice doesn't count twice, and each herald has to be caught in its own layer: a Leviathan's herald caught in the Temple doesn't count, only one caught in the Sanctum does. After a summon the set starts over, so the next summon needs all four again. If you finish a set during a fight or the cooldown, the summon happens as soon as the cooldown is over. Which ones you have so far is `game.state.heraldsForSummon` in the save, and the full list is `LEVIATHAN_HERALDS` in `js/fish-pools.js`.
- Prices are Sell Price like every fish (×1.5 with Ocean's Blessing; selling pays 75%). They go in the inventory, not the Rare list.
- `layerOnly: true` on a fish in Atlantis 1–4 keeps it out of the Temple; that's how the Coral, Royal and Kelp heralds stay in their own layer.
- **Admin panel:** the "Leviathan story" section lists which heralds you've caught toward the next summon. "Guarantee my next catch" lists each layer's herald.

## The Leviathan boss fight

1. **The summon.** When you've caught one of each Leviathan's herald, "The Leviathan has awoken" banner appears at the top of the screen with the Odyssey bow-string sound, wherever you are. The Leviathan is now in the Temple (`game.state.leviathanFight`).
2. **The Temple during the fight:** the "Leviathan hunt" backdrop (day and night), *The Final Battle* instead of the temple theme, and the location card says **Atlantis Level 6: Scourge of the Seas** when you arrive.
3. **You need Beast Hunter (resilience 15) to fish there.** Without it, pressing Cast Line or Drop Crab Trap in the Temple during the fight doesn't fish, and a message says "Resilience 15 is required to catch the Leviathan". Beast Hunter stays locked in the shop until you've caught the Bathyl core (see "Progression"). The heralds only need the Bathyl core, so you can summon the Leviathan before you have Beast Hunter. The fight then waits in the Temple for you, because the meter only fills while you're there.
4. **The Leviathan** (`THE_LEVIATHAN` in `js/fish-pools.js`) can only be caught in the Temple during the fight, with Beast Hunter. It rolls on its own before everything else. It's **1 in 1,100** at normal luck, and every kind of luck helps, like any other fish: everyone who can fight it has Ocean's Blessing, Poseidon's blessing and resilience 15, which makes it **1 in 381**, and with all 10 Bait Upgrades it's **1 in 191**. It's worth **$250,000** in Sell Price (×1.5 with Ocean's Blessing, like every fish), shows its card, and goes in your inventory and the Rare list.
5. **The pressure meter** (left edge of the screen) fills while you're in the Temple during the fight: empty to full in **2 minutes**, about 30–45 casts. That's roughly a 1 in 10 chance of catching the Leviathan per visit without Bait Upgrades, and about 1 in 5 with all 10. Leaving the Temple empties it, so it starts again when you come back. If it fills up, you're swept back to Pine Shoals and the Leviathan leaves.
6. **The fight ends** when you catch the Leviathan or the meter fills. Then it can't be summoned again for **15 minutes** (real time, kept when you close the game: `leviathanCooldownUntil` in the save).

A fight in progress is saved: reload in the middle and the Leviathan is still there (the meter starts empty). To change the numbers: `LEVIATHAN_FIGHT` in `js/game.js` (`pressureSeconds`, `cooldownMinutes`), `THE_LEVIATHAN` in `js/fish-pools.js` (`chance` is a tenth of the "1 in", like every luck fish; `price`) and `LEVIATHAN_RESILIENCE` in `js/progression.js`. The meter's pictures are `assets/costumes/pressureMeter/frame.png` and `fill.png`.

**Admin panel:** the "Leviathan story" section shows the fight (pressure, or the cooldown left, and whether you still need resilience 15) with **Summon now**, **End fight**, **Clear cooldown** and **Pressure 95%** buttons. The **Resilience** box sets your resilience.

## How catching works

1. Every fish you can catch right now rolls its own "pick random 1 to (its range)". It's caught if the number is 1, so every fish's odds match the "1 in ___" on its card.
2. If several fish are caught, the game averages their rarities (a 1-in-3 fish counts as 3, a 1-in-240 fish as 240). You get the fish closest to that average. If two are equally close, you get the rarer one, and fish that are exactly as rare are picked at random. **With maxed-out luck** (all 10 Bait Upgrades) you get the rarest fish that was caught instead.
3. If nothing is caught, everything rolls again until something is.

**The Leviathan's heralds are the exception.** Each gets one roll of its own before the other fish, so it's 1 in 100 at normal luck, however many other fish a place has. With full luck upgrades it's about 1 in 27. (The Bathyl core rolls before them, on its own odds.)

**The Temple of the Leviathan** (Atlantis Level 5) has every fish from Atlantis Levels 1–4, put together automatically by `buildTemplePool()`. A fish that's in more than one layer is added once, using the deepest layer's odds and price. Fish more common than 1 in 20 are left out (`TEMPLE_MIN_RARITY`). Fish that are 1 in 100 or rarer are 20% more likely there (`TEMPLE_RARE_BOOST`): a 1-in-100 fish becomes 1 in 83, and so does the Sanctum's Leviathan's herald. Fish marked `layerOnly` (the Coral, Royal and Kelp heralds) are left out.

A fish's rarity is its range at normal luck: `chance` for most fish, and `chance × 10` for fish with `luck: true`. Luck shrinks the ranges of the `luck` fish: the multiplier starts at 10, drops to 7 with Ocean's Blessing (resilience 7), each Bait Upgrade takes 5% off, and every resilience level adds +2% luck (see below). The code is `rollFishPool()` in `js/fish-pools.js`.

Fish you can't catch right now (wrong time of day, Resilience too low) don't roll at all.

## Progression

Resilience upgrades unlock fish, and XP levels unlock places. **Every resilience level also gives +2% luck and +20% XP, and these bonuses compound.** Level 6 gives +13% luck and ×3 XP, level 11 gives +24% luck and ×7.4 XP, Behemoth (14) gives +32% luck and ×12.8 XP, and Beast Hunter (15) gives +35% luck and ×15.4 XP. Tide Master is just a title, so it adds nothing more. Here's what each level gives:

| Resilience | Upgrade | Price | What it gives |
|---|---|---|---|
| 1–3 | Resilience upgrade | $500–$1,500 | Bigger fish in Pine Shoals (Humboldt Squid/Mahi Mahi, Tiger Shark, Snakehead, Great White) |
| 4 | Abyssal | $2,000 | Dumbo octopus, Angler fish, Kitefin Shark |
| 5 | Resilience upgrade | $2,500 | Whale shark, Swordfish |
| 6 | **Cryomorph** | $3,000 | The cold-water fish of Fridgid Expanse |
| 7 | Ocean's Blessing | $4,500 | ×1.5 money and better luck |
| 8 | Titan | $3,500 | Whales: Humpback, Minke, Orca, Narwhal, Giant Squid |
| 9 | Thalasser | $4,000 | Sperm Whale, **Immortal Kitefin shark** (1 in 1,150) |
| 10 | Tide Cast | $4,500 | **Ghost Crab** (night, 1 in 55) |
| 11 | **Reef Edge** | $5,000 | Spinner Dolphin, Great Hammerhead |
| 12 | Depth Bastion | $5,500 | Opens the Grand Coral Cave |
| 13 | Ironclad | $6,000 | dunkleosteus |
| 14 | **Behemoth** | $6,500 | Hidden fish: Golden Ray, FrostSpire Serpent, Kraken |
| 15 | **Beast Hunter** | $350,000 | Fishing in the Temple during the Leviathan fight, so you can catch the Leviathan. Locked (the black lock button) until you've caught the Bathyl core |
| — | Tide Master | free | The "you've finished" title, always last |

Hovering the resilience button in the shop shows the next upgrade, its luck and XP bonus, and exactly which fish it adds in each place.

Beast Hunter's art is bigger than the other buttons, so it sits behind the Inventory, Bait, Fishing rod and Crab cage buttons, and where they overlap it, the mouse goes to them. It's shown at 70% of the size it was drawn (`res` 1.7321 in `js/assets.js`; 1.2125 would be full size) so it fits between them. Saves from before Beast Hunter existed that had claimed Tide Master go back to Behemoth, so those players can buy Beast Hunter and claim Tide Master again.

**Selling.** Every fish you catch adds its price to Sell Price (x1.5 with Ocean's Blessing). Pressing Sell pays you **75%** of Sell Price, rounded down, and empties your inventory. (It used to be half; change `SELL_SHARE` in `js/progression.js` to adjust it.)

**How long it takes.** Fishing nonstop without the Fishing rod upgrades (about 5 s per cast) and buying resilience as you go: about **45 min** to reach Fridgid Expanse (XP level 10), **1 h 10 min** more to reach Grand Coral Ridge (XP level 20), and **2 h 10 min** more to reach Atlantis (XP level 45). That's about 4 hours in total (simulated: 45 min, 1 h 54 min and 4 h 03 min from the start). With all 4 rod upgrades bought early, casts are faster: about 32 min, 1 h 15 min and 2 h 32 min from the start. Because selling pays 75%, resilience runs ahead of the places: you usually arrive in Fridgid Expanse around resilience 6 and finish Behemoth (about 1 h 40 min in) before you reach Grand Coral Ridge. Players who also buy the 10 Bait Upgrades right after Behemoth catch rarer fish, which give more XP, so they reach Atlantis sooner (about 3 h 05 min). Players who skip resilience level more slowly, because resilience boosts XP.

**XP.** Each catch gives (random 10–75 + a bonus for the place) × a bonus for how rare the fish is × the resilience XP bonus. The place bonuses are Pine Shoals 50, Fridgid Expanse 75, Grand Coral Ridge and the cave 100, and Atlantis 140–250.

**Rarer fish give more XP.** The rarity bonus is the square root of (the fish's "1 in ___" ÷ 4), and never less than ×1. Luck doesn't change it: a fish is worth the same XP however lucky you are, and luck only makes rare fish come more often.

| Fish rarity | XP bonus | Examples |
|---|---|---|
| 1 in 4 or more common | ×1 | Boot, Cod, Coral Trout |
| 1 in 25 | ×2.5 | catfish, Shrouded pike |
| 1 in 100 | ×5 | Manta ray, Titanic pike, Leviathan's herald |
| 1 in 400 | ×10 | Humpback Whale, dunkleosteus |
| 1 in 1,000 | ×15.8 | Adam's first fish |
| 1 in 10,000 | ×50 | Kraken |
| Divine/Boss fish | ×85 | The Leviathan |

**Divine/Boss fish give 1.7× the XP bonus of the best secret fish** (secret fish are Behemoth's hidden fish and Adam's first fish; the best is the Kraken, ×50), so ×85, whatever their "1 in ___". Without this the Leviathan (1 in 1,100) would only get ×16.6. A fish is a boss with `boss: true` and a secret fish with `secret: true` in `js/fish-pools.js`; change the 1.7 with `BOSS_XP` in `js/progression.js`. With resilience 15 and Poseidon's blessing, one Leviathan is worth about 500,000 XP.

Level N → N+1 needs `base × (N + 3)^power` XP (rounded), with a different base and power for each stretch between area unlocks: levels 1–9 `313.2 × (N+3)^1.88`, 10–19 `423.8 × (N+3)^2`, 20–44 `81,463 × (N+3)^0.3`, and 45+ `179.72 × (N+3)^1.88`. Levels 10–19 climb steeply because that's when resilience (and its XP bonus) comes fastest; levels 20–44 are almost flat because XP income levels off after Behemoth. The XP needed never goes down from one level to the next, and leftover XP carries over. These are tuned so the times above still hold with rarity XP and 75% selling. The first level takes about 20 casts, and after that each level takes about 2–10 minutes. Change `RARITY_XP`, `RESILIENCE_BONUS`, `LOCATION_XP` or `XP_CURVE` in `js/progression.js` to adjust any of this.

## From the dev version

Everything that works in the dev version is included:
- **Redrawn art:** 15 fish cards, 4 backdrops, 2 boats, the stats panel and several shop buttons.
- **More Atlantis fish:**
  - **Level 2 (Ocean Palace)** gets 6 more fish. Moray Eel is now 1 in 3, so it makes up about two-thirds of Level 2 catches.
  - **Level 3 (Kelp Garden)** catches fish now: Kelpie, Abyssal (night), Kelp Dragon, Tidal whale, Angler fish, Kitefin, Shrouded pike, Mosshead and Leopard shark, plus five kelp-forest fish from Grand Coral Ridge (Sea Bass, Ghost Crab, Dumbo octopus, Orca and Giant Squid) at their Ridge odds and prices.
  - **Level 4 (Sanctum)** has Kelpie/Abyssal, Kelp Dragon, Tidal whale, Angler fish, Kitefin, Shrouded pike (1 in 25, $60), Mosshead (1 in 65, $120) and Leopard shark (1 in 100, $150), plus the Sanguine Snapper (1 in 600, $600), which is only found there.
- **Leviathan's herald** (1 in 100) could be caught in Atlantis Levels 1–4, and every third herald broadcast `'Leviathan has been summoned'`. It's now four heralds, one per layer, that need the Bathyl core, and the summon starts the boss fight (see "The Leviathan's heralds" and "The Leviathan boss fight").
- **Fish needed to move down Atlantis** (`ATLANTIS_FISH_NEEDED` in `js/progression.js`, and on each lock message): 350 fish in Level 1 (about 30 min), 290 in Level 2 (about 25 min), 700 in Level 3 plus a Kelp Dragon (about 1 hour), and 520 in Level 4 plus Poseidon's blessing (about 45 min). The times are without rod upgrades; with all four they're about 40% shorter.
- **Atlantis music, boats and poses:** music for every layer (Level 5 has the Leviathan temple theme), a boat for Level 2, and new fisher poses for Levels 4 and 5.
- **New sprites:** Poseidon's blessing (now a charm you can buy, see "Poseidon's blessing") and "The Leviathan has awoken" (`S.leviathanBanner`, now shown when the Leviathan is summoned), plus "The Final Battle" music (played in the Temple during the boss fight).

Fixed along the way:
- **Atlantis Level 3 bites now.** In the dev version the bite step was skipped there, so its fish only came from crab traps.
- **The herald** was "above 80", which made it 1 in 5 and impossible once luck improved. It's now 1 in 100 like its card, rolled on its own so the other fish in a place don't change its odds.
- **The Sanctum Kitefin** was "1.5 × Multiplier above 7", caught on about half of all rolls. It's now 1 in 110 like its card.
- **The Level 5 lock** checked 20 fish when clicked but 50 for its picture. Now the check and the picture always use the same number.
- **Locked Atlantis layers** now keep their "catch more fish" message on screen for 1.5 s.
- **The Level 4 XP bonus:** the dev's second "Atlantis Level 3" XP bonus (200) now goes to Level 4.


## Differences from the Scratch version

- **Saving.** Progress saves in the browser (`localStorage`). In Scratch, everything reset when the page reloaded.
- **Username.** There's no Scratch login, so you get a random name like `player4726`, kept in your browser.
- **☁ Snakehead quantity** is counted per browser instead of shared by everyone on Scratch.
- **Two small fixes.** Pressing "Start new save" on the title screen no longer leaves the title music playing over the game. Music also switches as soon as you pick a place on the map.
- **Parts left out.** The unfinished maze, Bestiary, Jungle and Aquarium screens, and the ban check for one username, were never reachable in the game, so they aren't here.
- **Smaller audio.** The long music tracks were re-compressed to MP3 to keep the folder smaller.

## Bugs fixed from the Scratch version

**Progression** (see the section above):
- **Prices** now match the button art. Ocean's Blessing is $4,500, and Titan through Behemoth cost $500 less than before.
- **Ocean's Blessing's** ×1.5 money and better luck now come at level 7, as its button says. Before, they came with Cryomorph at level 6.
- **Behemoth** can now be bought. Before, clicking it skipped straight to Tide Master, which is still free and still last.
- **Fish now unlock at the level whose button describes them.** Level 3 was empty. Level 11 only had a duplicate Caribbean reef shark, which is removed.
- **The unused Ghost Crab and Immortal Kitefin shark cards** are now catchable.
- **The cave arrow** stays faded and shows a "Locked" message until Depth Bastion.
- **The resilience button** shows Tide Master correctly after a reload.
- **The old XP curve** multiplied by 1.5 every level, so Grand Coral Ridge took about 43 hours and Atlantis (level 45) was unreachable. Atlantis still needs level 45, but it now takes about 4 hours.


**Earlier fixes:**

1. **Fish with a ".5" chance stopped appearing.** Scratch's "pick random" gives decimals when one end isn't a whole number. After a Bait Upgrade or Resilience Level 6, fish like Dumbo octopus, Tiger Shark and Blob fish rolled numbers like "1 to 71.5", which are never exactly 1. The range is now rounded, so these fish can always be caught.
2. **Bait Upgrade made fish rarer.** It added 1 to the Multiplier. Now each upgrade really is +5% luck: it takes 5% off the Multiplier, up to 10 upgrades (rare fish twice as likely). After that the button fades out. See `luckMultiplier()` in `fish-pools.js`. Saves from the first version turn their old bait upgrades into new ones.
3. **The Radioactive Shark was caught on every cast in Fridgid Expanse** because its Scratch block had an empty slot (`15 * ( )`). It's now as rare as in Pine Shoals.
4. **Crab traps:**
   - The button now says **$750**, which is what the shop charges. To charge $5,000 instead, change `CRAB_CAGE_PRICE` in `game.js` and the label in `assets/costumes/crabCageUpgrade/costume1.svg`.
   - Each trap uses up **one** cage instead of two.
   - Clicking "Drop Crab Trap" again drops another trap (if you have a cage) instead of restarting the 5-minute timer.
   - Traps keep counting down while the game is closed.
   - Fish cards already on screen no longer make extra copies of themselves when another catch comes in.

5. **New luck system** (see "How catching works"). It replaces the Scratch version, where several fish could hit on one cast and all of them added to Sell Price, and where a cast with no hits showed your previous fish again. Sandal, Coral Trout and Parrotfish were "1 in 1" in Scratch (caught on every roll), so they now use the odds printed on their cards (1 in 3, 3 and 4). Both kinds of ILLEGAL snakehead now need snakeheads left in the world.
6. **Fish that used "below 5" or "above 90" now use "equals 1".** These were the Radioactive Shark, Giant Squid, Whale/Basking Shark, Humpback and Sperm Whale, dunkleosteus, the second ILLEGAL snakehead and the Sentinal. They were 4 to 20 times more common than their cards said, so now they're exactly as rare as their cards.
- **Fishing rod upgrades sell out at 4.** The fourth one already takes the wait for a bite down to zero, but Scratch let you keep buying them (up to 8) for nothing. Now the button fades out like the Bait Upgrade's.

## Quirks still kept from the Scratch version

1. **The daytime Manta ray** goes into the normal Inventory instead of Rare inventory.

Original game by 705scratch on Scratch.
