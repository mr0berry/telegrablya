# SolBerry TODO

## Versions
Keep same features on all supported versions:
- 1.20.1 Fabric
- 1.20.1 Forge
- 1.21.1 Fabric
- 1.21.1 NeoForge
- 1.21.11 Fabric

Do not fix only one version if change is supposed to be shared.

## 1.21.11 Fabric render check
Latest render patch still need full in-game check:
- black hole must be behind food, food must stay on foreground
- cloud motion blur only on cloud, never darken whole screen
- starvation motion blur only on world, GUI must stay normal
- cloud spin food transition must be smooth, not disappear/appear
- skin second layer must not split from player model
- black hole must be shader/GL effect, not generated texture

## Known version problems to keep checking
### 1.21.11 NeoForge
- motion blur parity
- skin layer splitting
- black hole
- smooth food change while cloud spins
- crash when looking at player

### 1.20.1 Fabric / Forge
- last item in some lists was not selectable
- world motion blur must not blur opened GUI

## Vanilla health regeneration compatibility (player report)
Player wants only two morning food cravings and effects on completion, with otherwise vanilla survival mechanics.

Confirmed in all 5 main-source versions: FoodDataMixin cancels vanilla FoodData.tick whenever Berry is enabled. At default full hunger multiplier 1.0, Berry heals 1 HP every 80 ticks, while vanilla saturated rapid healing is 1 HP every 10 ticks. The separate removeVanillaSaturation option defaults to true; turning it off alone does not restore vanilla food tick.

- [ ] add explicit option for exact vanilla natural regeneration while cravings remain enabled
- [ ] preserve fast saturated healing at 20 hunger and regular healing threshold at 18+ hunger, plus vanilla exhaustion/saturation behavior in the option
- [ ] do not alter hunger drain, cravings, completion rewards or the existing custom regeneration mode when the option is off
- [ ] check compatibility with naturalRegeneration gamerule, starvation, regen bonuses, other health mods and non-default hunger settings
- [ ] implement and test on all five supported versions, then document the setting
- [ ] reply to player after implementation; current workaround maxRegenMultiplierAtFullHunger=5.0 only approximates speed and is NOT exact vanilla regeneration

## Starvation
- starvation effect immediately at 0 hunger
- health damage starts from next day, configurable
- recovery target configurable, default half hunger bar
- no starvation phases
- first person hand shake
- bent player pose
- darkening from top to bottom
- eating sound
- other players/animals can look like food while starving
- hallucination model must not blink/disappear
- animal / food / stretched steak / fixed random modes
- optional rerandomize
- starvation potion around 10/15 sec and lower recovery
- disabling starvation must return hand smoothly

## Eating players
Off by default.
- hold RMB
- gradual damage mode with hunger recovery
- instant eat mode with warning
- configurable duration and hunger recovery
- can kill / damage / affect hunger depending settings
- optional player head
- only while starving
- cannot eat self without starvation
- eating removes starvation
- death messages without final dot
- pixel circle progress indicator with starvation icon
- smooth circle then pixelized look

## Reroll
- lever inside cloud
- lever reward modes: morning / completed craving / completed sheet
- jackpot 5%, only first spin
- jackpot freezes hunger like full sheet
- reroll can reset completed cravings
- option to keep completed cravings
- roulette must actually stop on selected food
- sounds must match animation
- food must move away smoothly, not just disappear
- wind-up before spin

Animations:
- revolver
- magician
- portal
- UFO
- theater
- cane
- shadow
- black hole from side

## Cloud and UI
- old/new textures switch, new by default, with preview
- category + food mode must show both
- category cloud parity on all loaders
- motion blur while cloud spins
- custom values in wizard
- dropdowns where needed
- multiselect animation picker
- text must not cover buttons
- all bottom buttons clickable
- scrolling questions, can jump to later question
- discovered food from inventory / ingredients
- hunger spending speed presets + custom
- refresh time morning / timer

## Unlocks
- craving unlock editor
- advancements picker instead of manual IDs where possible
- show unlocks in advancement screen on Shift
- toast with newly unlocked cravings
- FTB Quests support
- BetterQuesting support where version allows it
- food/category picker instead of manual typing

## Food pool
- food can unlock when player got all ingredients
- cooked-food requirement on by default
- avoid raw food when cooked version is the intended one
- mob-drop progression can unlock related cooked food
- custom food items and changed food values saved in presets

## Addon compatibility / public API (planned)
Reference: Spice Of Life: Berry Edition x Origins Compat by LolaTnae
https://www.curseforge.com/minecraft/mc-mods/spice-of-life-berry-edition-x-origins-compat

- [ ] inspect how the Origins Compat addon integrates with Berry before designing new hooks; do not assume it uses Mixins or decompilation
- [ ] add a small documented API so other mods can extend cravings without patching Berry internals
- [ ] provide hooks for player-specific food restrictions, craving pool filters and optional food weighting (Origins and other mods)
- [ ] expose safe events for craving assignment, rerolls, completion and unlocks where needed
- [ ] keep craving selection and saved state server-authoritative; handle empty eligible pools
- [ ] maintain backwards compatibility and feature parity on all supported loaders/versions
- [ ] document API use and test with/without external addons before release

## Localization
Keep every language file in parity after UI/settings changes.
German currently has 365 translated keys in the tracked set.

## Build / testing
- check every supported project after shared changes
- do not assume one loader fix works on another
- keep source repo clean, no build output or logs

## Raven trials / Halloween (WIP branch)

Source branch: mr0berry/SOLberry / feature/raven-trials-candy-scaffold

- [x] 12 stationary candy placeholders (NeoForge 1.21.1 only)
- [x] 2 active candy slots, third only if current cravings completed
- [x] death resets candy selections; basic hunger costs
- [x] separate flat raven_trials dimension placeholder
- [x] basic raven sack block (dialogue placeholder)
- [ ] move candies to Fabric 1.20.1, Forge 1.20.1, Fabric 1.21.1 and Fabric 1.21.11 after compile checks
- [ ] real candy models/textures supplied by user
- [ ] build 12 arenas, difficulty progression and candy rewards (no crafting or random drops)
- [ ] raven sack village spawn, villagers' dialogue and crow cutscene
- [x] clickable trial selection followed by physical jump into hollow sack (NeoForge 1.21.1 prototype)
- [x] in-world 3D voxel ravens circling before/after teleport, no custom 2D loading screen
- [ ] eliminate any brief vanilla dimension loading screen after actual game tests
- [ ] raven bag lid and villager transformation animations, item-carry visuals
- [x] per-player server SavedData for 12 trials: attempts, wins, candy unlocks
- [x] clickable sack trial picker, server-only win callback, OP debugwin
- [x] ordinary inventory snapshot (main slots, armor, offhand); deny held cursor/crafting items
- [x] restore hooks for death, logout/relogin, escape, time limit and failed entry
- [x] fail-closed guard for known extra-slot mods (Curios, Accessories, Trinkets, etc.)
- [x] basic guards for breaking blocks, items, pickup, attacks and gamemode
- [ ] validate inventory escrow under restart/crash, full inventory, keepInventory and mod removal
- [ ] full modded inventory/ability/remote storage + multiplayer anti-cheese, no bypasses
- [ ] full dynamic arena instancing for several players in the same minigame
- [ ] in-world victory conditions for all 12 games (currently OP test only)
- [ ] witch iris: single dream splash bottle per life, sleep effect for enemies, player dream traversal
- [ ] spider caramel: triple shift, real wall/ceiling movement with camera/accessibility mode
- [ ] crow transformation: actual model/flight, invulnerability, totem/cooldown order tests
- [ ] true projectile reflection, rubber safe-place rebound, balancing
- [ ] candy status UI, translations in all supported languages
- [x] NeoForge 1.21.1 compile-only CI and asset checks (first GitHub run passed)
- [ ] client/server gameplay and multiplayer regression tests before merging; no JAR release in this prototype

## Winter update / Christmas + New Year (ideas, not final design)

One large seasonal update. Christmas and New Year share winter mechanics; Lunar New Year is only a possible later extension, not a third required event.

- [ ] Winter event runs throughout winter, with configurable dates, timezone, enable switches and separate Christmas/New Year moments (Dec 24–26, Dec 31–Jan 1, optional Jan 6–7; exact dates not final). Repeat yearly.
- [ ] Frozen cravings and food: follow the current Frosting / blizzard design below; earlier gradual freezing from neglect, weaker craving rewards and Cold Heart hunger inversion are superseded.
- [ ] Optional warming food category (soup/tea etc.): use available tags and configurable IDs/category editor, not translated names or recipe guesses as proof of temperature. Keep heat sources and/or passive thaw as a mod-independent alternative.
- [ ] Festive food: make arbitrary vanilla/modded food festive via wrapping/ribbon or similar; festive cravings can require this form. Preserve original item identity/components and consumption behavior; exact interaction and recipes TBD. No hardcoded guesses about which mod foods are festive.
- [ ] Gifts can randomly appear (e.g. after completing cravings); contain a craving for today or tomorrow, possibly additional/hidden/stronger/delayed cravings or a reward unlocked by eating the specified food. Tomorrow's gift should actually match the future assignment if advertised as such. Gifts for other players, including a craving chosen by sender, possible. No unwanted replacement of normal cravings; rules TBD.
- [ ] Seasonal gift reroll animation (wrap food in a box, open it to reveal new cravings; special jackpot/confetti; optional crow gag), frozen reroll with cracking ice, holiday cloud cosmetics. Seasonal visuals configurable.
- [ ] Letters: write to another player, yourself (future opening), Santa, or possibly public world greetings. Decide privacy and delivery rules, offline recipients, attachments/gifts, limits and moderation; no automatic sending outside current world/server. Santa request lets player choose a desired reward, potentially fulfilled by a chain of cravings and delivered in a present.
- [ ] Christmas wish / letter, festive feast (solo or shared), snowball reward accumulation, frozen timer, crystal cravings, ice mirror/copies, snowflake modifiers and delayed gifts are optional brainstorms, not committed features.
- [ ] Real-time New Year countdown; midnight animation, fireworks and special reward. Define authoritative timezone and offline claim window; do not require player online at midnight. No duplicate yearly claims.
- [ ] New Year's Miracle must feel powerful and rare (once a year); exact mechanic undecided. Candidates: long-lived rule change through winter, growing star, permanent small legacy upgrade, one-use major restoration/jackpot, or access to craving time manipulation. Avoid farming previous rewards or reset exploits.
- [ ] Craving timeline/history: see past assigned sets and completion, save/restore a previous set, preview future sets, swap today/tomorrow or replay a saved craving if balanced. Consider permanent read-only history with special manipulation via Miracle. Support day, timer and immediate replacement modes; define stable cycle IDs, deterministic future previews, duplicate reward protection and settings changes.
- [ ] Legacy rewards across singleplayer worlds in the same local installation/profile, never imported into dedicated servers or another server. Each server owns its own earned rewards. Consider cosmetics (cloud/reroll styles), commemorative year items or abilities; exact rewards TBD. Prevent local-file/creative claims from granting server-side benefits.

### Frosting / blizzard — current design (2026-12-14)

These decisions supersede older winter brainstorming where inconsistent. Do not implement Cold Heart, reversed hunger, extra movement/regen penalties or damage/negative nutrition from icy food as part of this design.

- [ ] Personal blizzard can happen randomly in winter or be triggered by drinking a powder snow bucket (minecraft:powder_snow_bucket). Return an empty bucket, preserve normal placement interaction and provide an in-game hint. Exact activation conditions, frequency, cooldown and Frosting thresholds TBD; do not make inability to complete cravings cause blizzards. No snowball feeding/cloud feeding.
- [ ] Use the personal cloud snowfall as a warning, then sweep the blizzard through the inventory. Freeze a random subset of food and cravings, not the entire food inventory. Exact probability/granularity and guarantees TBD; decide after playtesting. Keep non-food equipment effects visual only if used.
- [ ] Frozen unfinished cravings survive normal rerolls and day/timer refresh; preserve identity on death and reload. Manually break ice with repeated clicks, visible cracks, ice fragments and sound to allow replacement. Eating the required food normally completes the frozen craving, breaks its ice automatically and gives the ordinary reward. It is replaced the next day in daily mode; preserve normal refresh semantics for other modes (verify). No endlessly retained completed craving or repeated rewards.
- [ ] Food states: normal (100% nutrition), icy (ice overlay, two-stage consumption), bitten/thawed but untasty (70% nutrition). Hold RMB to gnaw off the ice, then eat the food; do not require a second click if still held. Ice stage is not a meal and must not consume the food, restore hunger, start post-eating healing, complete a craving, trigger a food effect, count for statistics or generate a container remainder. Releasing after the ice stage leaves that single food item thawed/untasty; do not thaw a whole stack by biting one item. Full inventory handling must be safe (no lost/duplicated item); gnawing ice at full hunger and actual eating eligibility need separate checks. Exact ice-stage duration TBD.
- [ ] Final meal restores 70% of SOLberry's applicable nutrition (configurable starting value 30% reduction), preserving fractional hunger and other base food rules. Apply once, including modded food and external nutrition overrides; no extra damage or negative hunger. Craving completion and existing rewards stay normal. Review the separate post-eating healing path (do not implicitly reduce health restoration by 30%; only hunger nutrition was agreed), effects and remainders to avoid double application. Heat-thaw option restoring normal nutrition/labels was discussed; exact heat sources, thaw timing and whether already bitten food recovers fully remain to be confirmed.
- [ ] Tooltip: append icy state to original food name, e.g. RU "Яблоко (ледяное)", generic RU "… (ледяная)" where grammatically appropriate; EN "Apple (Icy)". Descriptive line "Ледяной хруст" / "Icy crunch" (not an instruction like "Сначала сгрызите лёд"). After biting off ice show "Размороженная (невкусно)" / "Thawed (Not tasty)" with grammatical variants if needed. Show correct nutrition in existing SOLberry nutrition UI. Add a separate attribution line "SOLberry" below winter info in both states; keep original item/mod attribution intact. Normal food has no winter labels. Short localized text on all supported languages.
- [ ] Sound: during the ice stage use crunchy ice cracking/biting audio synchronized with the bite animation and particles; after the ice is gone use a slightly modified normal eating sound (untasty/thawed food), not the ice sound again. Normal warmed/ordinary food keeps its normal sound. Choose exact pitch/samples after listening; avoid overlapping default eating sound with ice-stage sound. Preserve food-specific consumption animation, drinking/remainders, interruption and multiplayer audio behavior.
- [ ] In-game discovery: informative powder snow bucket and Frosting effect tooltips, optional first winter tutorial assembled from snowflakes when the cloud first snows, replayable in settings. No reliance on Discord. Keep tutorial and effect text short; don't force modal during combat. Visual settings: blizzard effects toggle and particle count; hiding blizzard visuals must not hide frozen food/craving state.
- [ ] Ice rendering uses procedural pixel overlay matching item silhouette, icicles and same item state across inventory/hotbar, held first/third person, dropped items, frames, other players and modded screens; no generated texture replacement. Preserve item identity, NBT/data components, resource-pack model and lighting; keep state through move, split, merge, reload, death. Never merge stacks of different frost states unless explicitly designed safely.
- [ ] Review existing FoodItemRules, FoodDataMixin, FractionalHunger, SpiceOfLifeBerryEvents, PlayerCravings, PostEatingRegeneration, FoodFullEatingRules, hunger tooltip and actual consume hooks per version. Apply food penalty only to the actual successful final meal, not item-use start or ice stage. Ensure ice stage does not trigger vanilla or modded consume hooks. Test full hunger, starvation, fractional hunger off, creative, modded nutrition, food effects, edible blocks (separate feature), immediate/periodic craving refresh and server authority.

#### Inventory and backpack compatibility audit

- [ ] Check carried inventory extensions and internal portable storage separately: do not assume player.inventory includes every slot or that reading open GUI slots means they belong to the player. Decide whether closed/worn backpacks shield food or participate in blizzard before implementation (not yet agreed). Always preserve already frozen/untasty state in any storage and apply correct visuals/consumption after removal.
- [ ] Prioritize Traveler's Backpack (Fabric/Forge/NeoForge, including 1.21.11 releases; equip slot and feeding upgrade), Sophisticated Backpacks (Forge/NeoForge) and its unofficial Fabric port (1.20.1/1.21.1; nested backpacks, stack upgrades, automatic feeding, restocking). Inmis (Fabric, Trinkets), Scout (Fabric physical extra slots), Scout Forked where available, CompactStorage, Inventory Expanded (Fabric 1.21.11 inventory overhaul), Inventory Extended / Maikura Inventory Expansion where applicable. Verify exact version/loader availability before testing; this is a candidate list, not a claim of tested support.
- [ ] Check Curios, Trinkets and Accessories for worn storage slots; vanilla bundles and portable shulker boxes; vanilla inventory, offhand, cursor, crafting grid, container transfer, modded sorting/quick move and item pickup. Ordinary remote/chest contents must not be accidentally frozen merely because a GUI is open.
- [ ] Inspect each storage API and actual server-side persistence/writeback; use optional adapters/API hooks where needed, do not rewrite unknown NBT or assume all backpacks store items inside the stack. No mandatory external dependencies. Avoid double processing equipment referenced both by API and GUI, bounded traversal for nested containers, no item loss/duplication; avoid scan-every-tick overhead.
- [ ] Automatic feeding is a separate critical case: check whether feeding upgrades bypass normal player consumption and how to handle frozen food safely. Suggested fallback is to skip icy food rather than silently bypass the ice stage or destroy the entire stack; verify with each mod and decide final policy. Check thawed 70% nutrition and craving rewards with automation.
- [ ] Test split/merge, full backpack/inventory, oversized stacks/stack upgrades, moving an item mid-blizzard or mid-bite, disconnect/rejoin, server restart, death, nested bags, sorting, equipped/unequipped and placed backpacks, custom screens, resource packs, all supported loaders. Never claim compatibility without actual tests.

References for compatibility research:
- https://modrinth.com/mod/sophisticated-backpacks
- https://modrinth.com/mod/sophisticated-backpacks-unoffical-fabric-port
- https://modrinth.com/plugin/travelersbackpack
- https://modrinth.com/mod/inmis
- https://modrinth.com/mod/scout
- https://modrinth.com/mod/scout-forked
- https://modrinth.com/mod/compact-storage
- https://modrinth.com/mod/inventory-expanded
- https://modrinth.com/mod/inventory-extended
- https://modrinth.com/mod/maikura-inventory-expansion
- https://docs.illusivesoulworks.com/1.20.x/curios/inventory/basic-inventory
- https://docs.wispforest.io/accessories/developer/api_events

### SOLberry Wrapped / statistics (year-round foundation)
- [ ] Start recording actual gameplay as soon as possible; first 2026 Wrapped may cover only the short period after installation/update. Show honest coverage dates, never invent historical statistics.
- [ ] Inspect existing saved NBT/SavedData and recent craving history for recoverable data. Vanilla minecraft:used can optionally provide clearly labelled lifetime item-use context; not a precise annual food or craving history, and not the primary source.
- [ ] Record successful food consumption by registry ID (including modded items and edible blocks), quantities, distinct foods, assigned cravings and cycle IDs, completion/expiry/replacement, reward claims, rerolls/outcomes/jackpots, streaks, starvation, player eating, candy/trials, gifts and thawing where applicable.
- [ ] Store per-player, per-world/server data by real calendar year, with coverage start, schema/migration, efficient aggregation and bounded history. No telemetry/upload. Keep statistics independent of seasonal event toggles; configurable retention/privacy. Record server-side confirmed actions once, not interactions/failed attempts.
- [ ] New Year Wrapped: animated fullscreen cards like Spotify Wrapped, favourite foods, top foods, variety, most assigned/completed/missed cravings, completion rate, reroll luck, streak record and other supported mechanics. Optional tailored reward/culinary personality, only based on actual data; do not label a missed craving as disliked without evidence.
- [ ] Test persistence, reload/restart, death, multiplayer, multiple worlds, year transitions and all supported loader/version projects.

## Edible blocks as cravings (general feature, not winter-only)
- [ ] Support vanilla cake and modded food eaten directly from placed blocks (cakes, pies etc.) in craving pool, food categories, unlock rules, UI, rewards and Wrapped.
- [ ] Detect actual successful consumption server-side, e.g. cake bite/state change and final slice removal, rather than right click or placement. Cake slices count as eating; decide per-craving serving requirements. No double credit from overlapping food hooks, creative/non-eating interaction, candle placement, block break, or cancelled events.
- [ ] Provide registry-ID/tag/config or documented addon hook for modded edible blocks; don't assume all BlockItems are food. Allow custom mapping of block/serving to food identity and values, including blocks with nonstandard state or block entities. Preserve vanilla/modded hunger/saturation behavior and avoid changing the block itself.
- [ ] Verify compatibility and feature parity across Forge/Fabric/NeoForge on all five supported versions; add tests for full hunger, final bite, simultaneous players, modded cakes and ordinary item food.
