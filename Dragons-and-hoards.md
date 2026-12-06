### DRAGON {} on a lifeform

A lair's resident with a `DRAGON` block flies its own flight model instead of the stock Flyer logic, and breathes fire
(`Source/CreatureDragon.cs`). It needs a lair (`resident =` in a XENO_LAIR) and `unique = true`.

Routine: by day it perches on the lair model's `perch` transform (use `pen = perch`) and flies patrol circles round the
lair; at dusk it lands at `entrance`, walks in and sleeps on `den` (needs `SLEEP { sleepsAt = Night }`); at dawn it
walks out and takes off. Intruders inside `territory` are hunted: grounded targets get strafing fire passes, aircraft
are chased with lead pursuit, and anything at or inside the cave mouth makes it land and fight on foot. It gives up
after `disengageTime` seconds beyond `leash`.

| key | default | meaning |
|---|---|---|
| cruiseSpeed / maxSpeed / attackSpeed | 45 / 125 / 70 | m/s |
| accel | 16 | m/s² (decelerates 1.5× faster; dives add speed) |
| turnRate | 42 | deg/s at 50 m/s (scaled by 50/speed, clamped 0.45–1.6×) |
| climbRate / diveRate | 24 / 50 | m/s |
| patrolRadius / patrolHeight | 1800 / 260 | circuit round the cave mouth, metres above the lair |
| territory / leash / maxTargetHeight / disengageTime | 3500 / 7000 / 3500 / 25 | targeting |
| perchTime / patrolTime | 40, 140 / 70, 170 | seconds (min, max) |
| takeoffTime / landTime / walkSpeed | 2.6 / 2.4 / 4 | |
| breathRange / breathAngle / breathTime / breathCooldown | 75 / 18 / 3.2 / 6 | cone length (m), half-angle (deg), seconds |
| breathDps / kerbalDps / creatureDps | 160 / 70 / 400 | damage per second (parts go through BDArmory hitpoints when installed) |
| heat | 500 | K/s added to the skin of parts in the cone |
| flameSpeed | 55 | visual flame front speed |
| groundFireTime / groundFireRadius / groundFireDps | 8 / 7 / 35 | burning patches where the jet meets the ground |
| muzzle / head | mouth / head | transforms: flame origin, and head (head→muzzle is the aim axis) |
| breathAnim / airBreathAnim / flapAnim / glideAnim / diveAnim | breath / airbreath / flap / glide / dive | clips the dragon picks itself |
| wakeDistance / wakeChance | 45 / 0.25 | intruders this close to the sleeping dragon may wake it (per second) |
| massifHeight / massifRadius / massifFront | 0 / 220 / 100 | the lair model's own mountain, which PQS terrain doesn't know about: flight avoids it except on final approach |
| spotMessage / wakeMessage / roarMessage | | screen messages |

The fire is fake-volumetric: three crossed additive sheets with scrolling flame turbulence along the jet, additive
billow particles that swell and redden, smoke rolling off the end, embers and two flickering point lights, all simulated
in the creature's frame so the jet stays attached at any speed. Behaviours can set `CreatureController.AnimOverride` to
make a `MODEL` creature play any looping clip.

### HOARD {} on a XENO_LAIR

Treasure an EVA kerbal can take from beside the model's `hoard_##` transforms (field kit: **Take from the Hoard**).
Coins taken are saved per lair (`goldTaken`, `silverTaken` in the LAIR save node). Each grab provokes a `DRAGON`
resident; a sleeping one wakes with `wakeChance`, and the second grab always wakes it.

    HOARD
    {
        gold = 420            // coins in the hoard
        silver = 1600
        grabGold = 6, 14      // per grab (min, max)
        grabSilver = 15, 40
        range = 10            // metres from a hoard_## marker
        wakeChance = 0.5
        goldPart =            // optional: coin goods (default: the body's highest / lowest value XENO_GOOD coin)
        silverPart =
        message = ...         // shown on the first grab
    }
