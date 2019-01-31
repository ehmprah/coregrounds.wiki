# Table of contents
- [Introduction](#introduction)
- [Core Game](#core-game)
  - [Match Phases](#match-phases)
    - [Draft Phase](#draft-phase)
    - [Game Phase](#game-phase)
  - [Game Modes](#game-modes)
  - [Unit Types](#unit-types)
    - [Core](#core)
    - [Walls](#walls)
    - [Towers](#towers)
    - [Minions](#minions)
  - [Abilities](#abilities)
  - [Factories](#factories)
    - [Upgrades](#upgrades)
    - [Experience](#experience)
    - [Target Preferences](#target-preferences)
  - [Global Target](#global-target)
  - [Vision](#vision)
  - [Stats](#stats)
    - [Armor](#armor)
    - [Armor Penetration](#armor-penetration)
    - [Attack Speed](#attack-speed)
    - [Damage](#damage)
    - [Healing](#healing)
    - [Health](#health)
    - [Movement Speed](#movement-speed)
    - [Range](#range)
    - [Regeneration](#regeneration)
    - [Thorns](#thorns)
    - [Bounces](#bounces)
    - [Chain damage](#chain-damage)
    - [AOE Range](#aoe-range)
    - [Spawn speed](#spawn-speed)
    - [Stacks](#stacks)
    - [Movement Onset](#movement-onset)
    - [Movement Cooldown](#movement-cooldown)
  - [Status Effects](#status-effects)
    - [Invulnerable](#invulnerable)
    - [Rooted](#rooted)
    - [Stunned](#stunned)
    - [Slowed](#slowed)
    - [Chilled](#chilled)
    - [Lifelinked](#lifelinked)
    - [Hurried](#hurried)
- [Meta Game](#meta-game)
  - [Credits](#credits)
  - [Free picks](#free-picks)
  - [Unlocks](#unlocks)
    - [Units & Abilities](#units--abilities)
    - [Modifications](#modifications)
    - [Emotes](#emotes)
    - [Colors](#colors)
    - [Skins](#skins)
    - [Backgrounds](#backgrounds)

# Introduction
Coregrounds is a cross-platform multiplayer tower defense game. It pits two players against each other on a shared battlefield spanning 15 x 7 tiles, with a core in diagonally opposing corners. Players may build walls and spawn minions which move between them. They may build and move towers on top of walls and use abilities to their advantage in order to defend their own and destroy the enemy core.

# Core Game

## Match Phases
Coregrounds matches have two phases: the draft phase, a preparation phase during which both players pick the units, abilities and modifications they will use in the subsequent game phase.

### Draft phase
Both players each ban one unit and one ability before picking five units and three abilities. One of both players will be randomly chosen to begin the draft. Players have 45 seconds to choose a unit or ability when it's their turn. If they fail to, one will be chosen for them at random. The pick and ban order is as follows:

1. Player A: ban unit
1. Player B: ban unit, ban ability
1. Player A: ban ability, pick unit
1. Player B: pick unit, pick unit
1. Player A: pick unit, pick unit
1. Player B: pick unit, pick unit
1. Player A: pick unit, pick unit
1. Player B: pick unit, pick ability
1. Player A: pick ability, pick ability
1. Player B: pick ability, pick ability
1. Player A: pick ability

At the end of the draft phase, players can choose their modification page. Modifications are small bonuses granted to all or specific units or abilities, which can be unlocked and configured between matches.

### Game phase
The game phase will take as long as it takes either player to destroy the enemy core. If a player should disconnect, the game will continue. Players can reconnect to running games at any time. Players can also surrender matches, which will destroy their own core and make them lose immediately.

## Game Modes

Mode | Description | Credits
---- | ----------- | -------
*AI* | Single player match against a bot. | unlimited
*Casual* | Two player multiplayer match. | unlimited
*Ranked* | Ranked two player multiplayer match. | unlimited
*Private/Casual* | Two player multiplayer match; one player creates a private match and shares the access code for the other player to gain access. | 5 private matches per day
*Private/Randomized* | Private match where the draft phase is automated and all units and abilities will be picked at random. | 5 private matches per day

## Unit types

### Core
Both player's cores are diametrally opposed in the bottom left and the top right corner of the map. Cores are the units with the most health in game, but they don't regenerate it themselves like most other units do. They can be healed by units and abilities, though. Cores neither move, nor attack.

### Walls
Walls are the only unit in the game which does not need to be picked; every player always has this unit available. Walls can be placed on tiles as long as there is no other wall or unit on this tile and as long as there's a path between both Cores left. Walls obstruct the movement of minions, which can only move on tiles without walls.

Walls can take damage and be destroyed, unless they are occupied by a tower. Once built, a wall can only be destroyed by damage or by certain abilities; without those, you cannot destroy your own walls. Walls touching the core or another wall get an armor bonus ("chaining") for each wall in the chain, up to a maximum of ten walls; this chain bonus only counts horizontally and vertically, not diagonally.

At the beginning of the match, both players have a stack of seven walls at their disposal; they can only build farther than five (horizontal) tiles away from their core after they've placed all of these walls.

![](https://files.slack.com/files-tmb/T1N5B18A2-F7UECDVBK-2dbbd270ac/image_720.png)

### Towers
Towers can only be placed on empty walls. As opposed to walls and minions, each type of tower can only exist once on the battlefield; most towers can move between walls, though. Should a tower be destroyed, it can always be rebuilt once the tower's factory has completed the tower's 7 second death cooldown. If the tower already is on cooldown when it dies, the 7 second death cooldown will be added to the current cooldown.

Apart from the death cooldown, towers have to complete cooldowns for movement, upgrades and rebuilding. On cooldown, towers can neither attack nor move, but still take damage. The movement cooldown is usually split into a windup to prepare the movement and another cooldown once it has reached the target wall. Upgrade and rebuild cooldowns depend on the amount of upgrades a tower has: Without any, building is instant and the next upgrade at 5 seconds. Both building and upgrade cooldown increase by 5 seconds for each upgrade a tower has.

_Caveat: All towers get a flat 30% damage reduction. Movement and upgrade cooldowns do not cancel a tower's reload progress._

### Minions
Minions can not be controlled directly and move automatically along the shortest path to the enemy core. All minions will wait on collision with an ally or enemy and only move where there is room to move. Some minions ignore collision with allies and enemies, but will wait for other allied minions which ignore collision.

Minions that reach the enemy core will do their remaining health as damage to the enemy Core. As opposed to towers, each minion can exist multiple times on the map. Each type has a stack limit, though: if a minion is at maximum stacks, you will have to spawn those before new ones can be produced.

There also is an overall maximum of minions each player can have on the map; once this minion limit is reached, spawning a new minion will make the foremost explode for its remaining health as damage to all enemies around it. Each minion exploded this way will not trigger any on-death effects and also inflict a burn effect on _all_ of your minion factories, which will halve their spawn speed for 2 seconds. The duration for this effect stacks, so exploding 5 minions at once will result in a 10 second minion limit burn effect.

_Caveat: Minions which have just been spawned will not attack until they have started moving from the core. Minions exploded via the minion limit mechanic will not execute any on-death effects._

## Abilities
Abilities can be used to heal or deal damage, to buff your own, to debuff enemy units or gain various other advantages. Each player has three different abilities at their disposal for each match. Abilities can be used any time once their cooldown is ready, but they start the match on cooldown.

## Factories
Walls, minions, towers and abilities are "produced" by factories. In the case of walls and abilities they don't do more than keep track of when you can build the next wall or use the next ability, but for minion and tower factories there's more:

### Upgrades
Each minion or tower factory can upgrade 3 diffferent stats, each four times from level 1 to level 5. Upgrades will trigger a cooldown, during which the factory can't be used.

Towers will be affected from this upgrade cooldown, while minions are not; you can't spawn new minions and no new ones are produced while you're upgrading a minion. The unit's stat is improved once the cooldown is done. Towers do not have to be rebuilt for the change to affect them; minions however are not retroactively upgraded, only new spawns after the upgrade will benefit from the upgrade.

Each upgrade increases the duration for the next by 5 seconds (to a maximum of 60 seconds for the last upgrade). The difference between a units highest and lowest stat can not be more than two, so you'll have to upgrade all three stats to level 3 before you can max the first one.

### Experience
Minions and towers generate experience for their factory: they generate a little bit over time and for dealing damage, taking damage, healing, and killing enemies. Some units also gain experience by helping others: the Freezer for example will get 50% of the experience another unit gets for damaging or killing a chilled unit. Attacks against the core yield triple the experience for dealing damage.

How much experience factories gain depends on the unit type; units that deal damage generally don't gain experience for taking damage, and vice versa. There are also experience modifiers per unit type; some units just get less experience overall for balancing reasons. And last but not least: the amount of upgrades and experience levels a unit has also affects the amount of experience they gain: at level 0 and without upgrades they get 320% experience; for each upgrade and experience level, they get 10% less XP.

Minion and tower factories can level up 20 times. Each experience level provides a 2% bonus to most stats (the exact bonus may differ from unit to unit and from stat to stat for balancing reasons).

_Caveat: Units spawned by other units share their parent's experience level and target preferences. Also, if multiple units kill another at the same time, the experience reward for the kill is shared._

### Target Preferences
For most factories you can set specific target prefences and choose which enemies your units should attack. You can set different target priorities:

* FIRST: Target the unit closest to your core
* HIGH: Target the unit with the highest current health
* LOW: Target the unit with the lowest current health
* RANDOM: Target a random unit in range

This target preference will automatically prioritize unit types in the following order: Cores, Towers, Minions, Walls. If one of your units has the LOW target preference and has an enemy tower and an enemy minion in range, it will attack the tower.

Apart from the target preference, you can also toggle unit types as targets altogether, and for example tell a unit to target minions and towers, but no walls.

## Global Target
Apart from the automatic targeting, you can also mark enemy units as the global target, which will get attack by all of your units in range. The global target can be turned on, turned off or changed at any time.

## Vision
The Coregrounds are covered by a fog of war, which units will reveal according to their range. If a unit's range covers the center of a tile, it will be fully revealed. If a unit's range covers a tile marginally only, it will be partially revealed, which means walls will be visible underneath, but towers and minions will not.

## Stats

### Armor
Reduces incoming damage according to this formula:

`DAMAGE * 100 / (100 + ARMOR)`

### Armor Penetration
Is subtracted from the target unit's armor before damage is calculated.

### Attack speed
The amount of times a unit can attack per second.

### Damage
The amount of damage a unit can deal with its attack.

_Damage calculation: Damage will only be calculated for units which are not invulnerable, for example walls below a tower or units with the [invulnerable](#invulnerable) status effect. If the target hast the [lifelink](#lifelink) status effect, the damage will be distributed once between all linked allies before further calculation._

_After those effects, the damage will additively include several modifiers, e.g. damage vs. entity type or damage vs. crowd controlled enemies on the attacker's side and damage reduction and armor on the target's side, before the damage will be dealt._

_Based on the amount of damage dealt, the target will now deal thorns damage, if eligible, and distribute experience to the target, the attacker and assisting units._

### Healing
The amount of health a unit can heal with its "attack".

_Healing calculation: Healing will only calculated for targets which are below full health. Similar to damage, healing will be routed through the "healing received" modifier on the target side before it is applied. The healing unit will then get a percentage of the amount of health healed as experience._

### Health
The amount of damage a unit can sustain before it is destroyed.

### Movement speed
The speed at which units can move. For minions, this is the amount tiles they can move across per second.

_Caveat: As towers move in two steps, the movement windup and the movement cooldown, their movement speed is modifier which will affect the durations of the movement windup and cooldown._

### Range
The distance a unit can reveal the fog of war and the maximum distance to attack a target.

### Regeneration
The percantage of their maximum health a unit recovers each second.

### Thorns
The percentage of damage taken a unit reflects to the attacker.

### Bounces
The amount of times a unit's projectile will jump to new targets.

### Chain damage
The amount of damage remaining for a projectile's next hit.

### AOE Range
The range of a projectile's area of effect.

### Spawn Speed
How many minions a factory can produce per second. _Caveat: Minions only._

### Stacks
How many minions a factory can produce at a time. _Caveat: Minions only._

### Movement Onset
The cooldown before a tower will move to a new wall. _Caveat: Towers only._

### Movement Cooldown
The cooldown after a tower will move to a new wall. _Caveat: Towers only._


## Status effects
Many attacks or abilities attach status effects to their targets, which are usually buffs or debuffs. Status effects affect the remainder of cooldowns, movements and attacks, based on the current progress and the (temporarily) changed stat.

### Invulnerable
The unit is impervious to damage.

### Rooted
The unit is unable to move.

_Caveat: Counts as crowd control. Towers on the move cancel their movement when rooted._

### Stunned
The unit is neither able to move, nor attack.

_Caveat: Counts as crowd control. Stuns interrupt all attacks and movements._

### Slowed
Has decreased movement speed.

_Caveat: Counts as crowd control._

### Chilled
Has decreased attack and movement speed.

_Caveat: Counts as crowd control._

### Lifelinked
Shares damage and healing with other lifelinked allies.

### Hurried
Has increased movement speed.

# Meta Game
Coregrounds features a vast progression beyond the core game. For each match, players will get credits based on their performance. Players can use those credits to unlock units, modifications or visual customizations to use in the core game.

## Credits
Players get credits for every match, regardless of wether they won or lost. The amount of credits receives depends on multiple factors, of which winning is but one.

The amount of credits received can be increased by different bonuses: there's a daily bonus of up to 100% which increases by 10% for every consecutive day you play at least one match (and decreases by 20% for each day you don't).

And there are boosts which can be purchased in the store: a permanent boost, a boost over time and a boost per win. Apart from these boosts, you can also buy a flat amount of credits in the ingame store.

## Free picks
Every day, a different set of 6 towers, 6 minions and 8 abilities is available for all players to choose from, regardless of wether they have unlocked them or not. This serves two purposes: new players can immediately play the game without having to unlock units first; and all players can try out new units every day before unlocking them.

## Unlocks

### Units & Abilities
Players can unlock towers, minions and abilities. Once unlocked, they become available to pick from in the draft phase of the next match.

### Modifications
Players can unlock both modifications and additional modification pages. Once unlocked, they can arrange all the modifications at their disposal on every modification page. Every modification can be used in different pages in as many slots as possible, it does not have to be unlocked again for multiple use.

### Emotes
Players can send emotes to their opponents during a match; they can also unlock additional emotes to choose from.

### Colors
Each player's units and client have a main color; this color can be changed between matches and additional colors can be unlocked. Colors will be shown on your opponent's side accordingly, except if the color is the same or the contrast between both colors is too low.

### Skins
Units can also be visually customized with skins. Once a skin is unlocked, you can choose it for its unit. Unit skins will be shown on your opponent's side as well.

### Backgrounds
Players also can unlock and choose a background for their game client.