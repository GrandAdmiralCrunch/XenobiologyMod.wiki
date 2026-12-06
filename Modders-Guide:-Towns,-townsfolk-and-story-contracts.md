## Towns, townsfolk and story contracts

### Townsfolk
- **Who counts:** any lifeform that speaks a `XENO_LANGUAGE` and lives in a lair, whether as its `resident` or in one of its `FLOCK`s.
- **Peaceful by default:**
  - They attack only when provoked (`ATTACK { onlyWhenProvoked = true }`, plus the vault alarm).
  - A visitor is greeted by at most two townsfolk, who stop 4–6 m away. The resident and any `astronomer` variant always greet.
  - Everyone else glances up and carries on working.
  - `merchant` and `warden` variants keep their posts.
- **Indoors:**
  - A townsperson's ground ray starts 1.6 m above its last footing, so it walks under roofs, awnings and ceilings instead of onto them.
  - Walls and furniture block it: a horizontal ray at knee and chest height, or a step up of more than 0.6 m.
  - A townsperson spawned indoors is settled on the floor.

### Lair keys for towns
- `nightAbandoned = true`: nobody sleeps there.
  - At dusk every townsperson walks out to the lair's `entrance` spot and vanishes.
  - In the morning they walk back in from it to their `FLOCK` spots.
  - Used by Kesh-ura.
- **Lights** whose object name starts with `indoor` (e.g. `indoor_light0`) burn day and night while a vessel is within light range. All other lights follow `lightsNightOnly`.
- `clearScatters` / `scatterClearRadius` clear Parallax Continued scatters around the site.
  - They work with BurstPQS.
  - Quads that were built before the mask existed are re-scattered automatically.

### Trade routes, gathering and workshops (added round 12)
Each town's `XENO_MARKET` should **sell** what the town makes cheaply and **buy** what other towns make dearly; the
difference is the player's profit for carrying it. The trade window shows, under each good for sale, what it fetches at
markets the player has already traded at ("Fetches 9 at Highvale, 10 at Ruunsul").

A `XENO_SETTLEMENT` can also have:
```
    GATHER                               // something a visitor may take with their own hands
    {
        name = face
        displayName = the ore face
        at = adit                        // a spot (empty) in the model
        radius = 7
        good = xenoOreBasket             // a XENO_GOOD
        count = 1                        // per gathering
        verb = Hew ore                   // the EVA button
        seconds = 8                      // how long it takes (the kerbal must stay in range)
        perDay = 6                       // per town per local day
        language = aveina_vael           // optional: needs this stage (or a communicator)
        minStage = names
        text = %who% swings a borrowed pick at the green seam...   // %who% = the kerbal's name (no braces in cfg values!)
    }
    WORK                                 // a townsperson turns your goods into others, for a fee
    {
        name = smelt
        displayName = smelt-house
        at = smelter
        radius = 7
        workerVariant = smith            // someone of this variant must be at work within 18 m of the spot
        input = xenoOreBasket
        inputCount = 3
        fee = 1                          // silver
        output = xenoBronzeIngot
        outputCount = 1
        perDay = 4
        verb = Have the smith smelt it
        language = aveina_vael
        minStage = numbers
        text = The smith tips your ore into a furnace... %who% is handed a warm bronze ingot.
    }
```
Counters for story contracts: `gathered:<part>`, `made:<part>`, `sold:<part>`, `earned` (silver).

### XENO_STORY: hand-written career contracts
These are offered one at a time as their prerequisites complete, and completed from the plugin's own state. They need no Contract Configurator.
```
XENO_STORY
{
    name = my_story
    body = Aveina                     // must have been reached; rewards scale with it
    requires = other_story            // comma list; all must be completed first
    title = ...
    synopsis = ...
    description = ...
    completed = ...
    fundsAdvance = 10000
    funds = 80000
    reputation = 30
    science = 20
    prestige = Significant            // Trivial | Significant | Exceptional
    CONDITION { type = surveyed  lair = aveina_highvale   label = ... }            // or lair = * with language = <XENO_LANGUAGE>
    CONDITION { type = stage     language = aveina_vael  stage = numbers  label = ... }
    CONDITION { type = study     lair = aveina_highvale  study = stele    label = ... }   // a XENO_SETTLEMENT STUDY
    CONDITION { type = dialogue  dialogue = ruunsul_astronomer  count = 3  label = ... }   // stories heard
    CONDITION { type = recovered parts = xenoAveinaiGold, xenoAveinaiSilver  count = 1  label = ... }   // goods brought home
    CONDITION { type = sold      parts = xenoSaltCake  count = 8  label = ... }   // goods sold to any XENO_MARKET
    CONDITION { type = made      parts = xenoBronzeIngot  count = 1  label = ... }   // goods made for you at a WORK (below)
    CONDITION { type = gathered  parts = xenoOreBasket  count = 6  label = ... }     // goods taken at a GATHER (below)
    CONDITION { type = earned    count = 100  label = ... }                          // silver earned selling in markets
    CONDITION { type = discovered lifeform = aveina_aveinai  label = ... }
}
```
- Typos (unknown lairs, languages, stages, studies, dialogues, parts or prerequisites) are logged as warnings at load.
- Completion is stored in the save, so a story is never offered twice.