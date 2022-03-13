# Index

1. [Story Overview](#Story-Overview)
   1. [Context](#Context)
   2. [Story](#Story)
2. [Game Pillars](#game-pillars)
3. [Features](#Features)
4. [Camera](#Camera)
5. [Game Flow](#Game-Flow)
6. [Controls](#Controls)
   1. [Keyboard](#Keyboard)
   2. [Controller](#Controller)
7. [Front-end of the game](#Front-end-of-the-game)
8. [Player Characters](#Player-Characters)
   1. [Metrics and Stats](#Metrics-and-stats)
      - [Revenant Stats](#Revenant-Stats)
      - [Sage Stats](#Sage-Stats)
   2. [Skills and Upgrades](#Skills-and-Upgrades)
      - [Common Tree](#Common-Tree)
      - [Revenant Skill Tree](#Revenant-Skill-Tree)
      - [Sage Skill Tree](#Sage-Skill-Tree)
   3. [Inventory](#Inventory)
9. [Entities](#Entities)
   1. [Enemies](#Enemies)
      - [Minions](#Minions)
        - [Ghoul](#Ghoul)
        - [Cultist](#Cultist)
        - [Kaboom](#Kaboom)
        - [Placeholder04](#Cultist)
        - [Placeholder05](#Cultist)
        - [Placeholder06](#Cultist)
        - [Placeholder07](#Cultist)
        - [Placeholder08](#Cultist)
      - [Mini-Bosses](#Mini-Bosses)
        - [Seal Guardian](#Seal-Guardian)
        - [Corrupted Purifier](#Corrupted-Purifier)
        - [Placeholder03](#Cultist)
        - [Placeholder04](#Cultist)
      - [Run Boss](#Run-Boss)
        - [Eosphoros](#Eosphoros)
        - [Raven](#Raven)
   2. [Friendly Folk](#Friendly-Folk)
10. [Map Drops and Materials](#Drops-and-materials)
   1. [Types of drops](#Types-of-drops)
11. [Maps](#Maps)
   1. [Hub Map](#Hub-Map)
   2. [Map Generation](#Map-Generation)

***

## Story Overview
### Context
![Catacombs1](https://user-images.githubusercontent.com/44169046/157414675-246b6bdf-4bce-4cc3-b5b6-566ccce0f1f7.PNG)

After death there is the soul world, a world divided in three big empires: heaven, purgatory and hell. There was perfect peace between them a century ago, when Nix, the hell king, decided to stop that peace by sending an army of demons with the mission of conquering the other two empires. 

In this situation the “Purifiers” emerged, a group of beings chosen by Helios, the heaven king. This creatures had supernatural force and were Gaia bearers, gloves created by angels in heaven which are able to collect souls from hell beasts and use their powers against themselves.

Purifiers fought during decades against Nix, impeding him from conquering the territory. The major problem of this is that Purifiers were scarcer and scarcer as decades went by. After 80 years of war, Purifiers had to back up reaching heaven's gates.

It all seemed lost and the worst was being expected, Nix was going to control the three empires until…


### Story
![Catacombs2](https://user-images.githubusercontent.com/44169046/157415648-794e862f-0e8e-4fcf-a368-e32f645ec027.PNG)

The game starts with the protagonist waking up inside a room of an unknown stone structure in the dark and with a heavy and humid atmosphere. The protagonist doesn’t remember or know anything and after completely waking up he leaves the room.
Outside of the room there is a long and dark corridor with some candles, on one side a figure can be seen. It’s a figure of a man with a mage habit whose hood partially covers his face, the man is sitting on the floor while supporting he’s back on the wall. He’s carrying a staff and on one arm he has a strange glowing glove. The mage calls the protagonist and he slowly moves towards him, once close it can be seen how the man is vomiting blood from his mouth. Without hesitation the man tells our protagonist the direction he has to take to get to a safe place and asks him to carry with his staff along with a bag with herbs.

Following the man’s indications the protagonist moves along some rooms with obstacles until finally getting outside the structure. It is very dark and after some seconds once the eyes are used to dark, it can be seen how our protagonist is inside a gigantic catacomb with a town in the middle and what seems to be an enormous maze that is constantly shifting.
Once there our protagonist meets an old man that just by seeing the staff he immediately understands the situation. He only tells our protagonist to follow him because they don’t have much time until the maze “eats them”.

On arriving to the town, we see how this one is very unpleasant and morbid.


## Game Pillars
![GamePillars drawio (1)](https://user-images.githubusercontent.com/44169046/157423983-a5820b9b-2b55-4d3a-82d9-efdfbf525e6f.png)

## Features

## Game Flow
![Project2 game flow diagram drawio](https://user-images.githubusercontent.com/44169046/157429406-dc83248e-6412-4e7d-ade0-e61608db4e06.png)
[Click this link for a better view of the image](https://user-images.githubusercontent.com/44169046/157429406-dc83248e-6412-4e7d-ade0-e61608db4e06.png)

## Controls
### Keyboard

![Keyboard](https://user-images.githubusercontent.com/44169046/158056680-0cec0330-9bf0-4f6a-9343-324eb5bff201.png)

### Controller

![Controller](https://user-images.githubusercontent.com/44169046/158056678-bb336fac-e549-4999-aa29-08f110327ccf.png)

## Front-end of the game

## Player Characters
There is only one playable character being its name whatever the player decides it to be. This character will be able to become two different classes that will modify its gameplay and appearance apart from a blank class that will be only playable during the tutorial before the player decides which class to play. After deciding the class, the player will be able to change it at will from the in-game hub(village).

### Revenant
![Revenant](https://user-images.githubusercontent.com/44169046/157430256-e1bc2921-6057-4847-8a2d-bd3a475f927d.PNG)\
_Revenant concept art_

A melee class that empowers its basic attack and is able to cast powerful buffs on itself both for protection and aggression.
It's aimed to be a class for those players who like to play straightforwardly.

Difficulty: Easy

**Characteristics:**
- Good constant damage
- Low burst damage
- Low mobility
- Good Resistance

### Sage
![Sage](https://user-images.githubusercontent.com/44169046/157430664-71a524c3-b280-4810-bf4d-c57218120389.PNG)\
_Sage concept art_

A ranged class that uses the power of the gauntlet to keep oneself on a safe distance from the enemies while casting spells.
It’s aimed to be a class for those players who like to play more tactical and have some control while confronting enemies

Difficulty: Medium

**Characteristics:**
- Medium damage
- Good area burst damage
- Medium mobility
- Squishy

### Metrics and Stats

Every playable character has the following metrics and stats, the value of this stats will change depending of class.

|Health|*Simple health, like any other game*|
|-|-|
|Shield|*The shield is a stat that is applied on top of the health. If the player has active shield, the shield will have to be depleted before the player starts losing health.*|
|Armour|*A stat that reduces the amount of damage received by the player. 1 Armour = 0.4 Damage Reduction*|
|Damage|*It is what reduces health and shield. This damage is only applied on basic attacks.*|
|Attack speed|*Determines the number of basic attacks.*|
|Movement speed|*Determine the speed which the player moves.*|
|Dash speed|*Determines the speed which the player dashes.*|

The following are the common metrics and stats with its initial value. Those stats are the same regarding of the class the player is playing and it will remain the same even if the player switches class.

|Luck|10%|*Helps the player get better cards(Spells) during a Run*|
|-|-|-|
|Soul Gain|0|*Increases the amount of points used on upgrades that the player will get from enemies*|

The following metrics for each class are only a placeholder, those metrics might change on later development.
Those are the class base metrics (without any modifier). Some stats might change during the game depending on the character’s tree upgrades.

#### Revenant Stats

|Health|100|
|-|-|
|Shield|0|
|Armour|20|
|Damage|20|
|Attack speed|0.75/sec|
|Movement speed|3|
|Dash speed|5|

#### Sage Stats

|Health|90|
|-|-|
|Shield|0|
|Armour|10|
|Damage|10|
|Attack speed|0.5/sec|
|Movement speed|3|
|Dash speed|5|

### Skills and Upgrades

**Types of skills:**
- Damage dealing
- Shielding/Healing
- Movement
- Crowd control

Almost every skill has up to 3 levels:
- Level 1: Unlocks the skill.
- Level 2: Improves the skill and makes the next skill on the branch available to unlock.
- Level 3: Improves the skill.

The only skills that don’t are the late game skills of each class called “”, those ones are instantly unlocked at “level 3” and can be upgraded to level 4.
- Level 4: Further improves the skill.

Those skills are the rarest dropped on the game and have only 1 use.
When playing each level of unlocked skill can be dropped. To differentiate skills on the ui the border of the skill are of different colours, once the player uses the skill, a particle effect of the same colour appears around the player.
- Green lvl.1
- Blue lvl.2
- Purple lvl.3
- Yellow lvl.4

The skill tree is divided into sections that are only accessible if the previous skill has been upgraded to the second level and the player has unlocked the necessary skill slots.


**Types of upgrades:**

|Skill|*Increases the number of active skill slots, each upgrade adds 1. Max.4*|
|-|-|
|Deck|*Increases the size of the deck, each upgrade adds 1.*|
|Soul gain|*Increases the amount of souls received from enemies. Each upgrade adds 1%.*|
|Health|*Increases total health. Each upgrade increases the health 5 points.*|
|Armour|*Increases total armour. Each upgrade increases the armour 4 points.*|
|Luck|*Increases the chance of getting better cards during a run. Each upgrade increases the luck 1%.*|
|Damage|*Increases the basic attack damage. Each upgrade increases the damage 4 points.*|
|Attack speed|*Increases the basic attack speed. Each upgrade increases 0.05/sec.*|
|Class|*Unlocks a new class*|


#### Common Tree

The following upgrade tree is applied to both classes.\
![CommonSkillTree drawio](https://user-images.githubusercontent.com/44169046/157501754-c6433591-8221-458f-b9d0-5fb2c5f22712.png)\
[Click this link for a better view of the image](https://user-images.githubusercontent.com/44169046/157501754-c6433591-8221-458f-b9d0-5fb2c5f22712.png)

#### Revenant Skill Tree

All skill names and parameters are provisional.\
![RevenantSkillTree drawio](https://user-images.githubusercontent.com/44169046/157502062-42dacab7-1a5d-43b2-a135-374e44023941.png)

|Name|Uses|Description|Values LVL.1|Values LVL.2|Values LVL.3|Values LVL.4|
|-|-|-|-|-|-|-|
|Purified Sword|3| Next 5 basic attacks have extra damage|*damage +5*|*damage +5<br><br>Last basic attack stuns for 1 second*|*damage +10<br><br> Last basic attack stuns for 1 sec.||
|Soul Shield|3| Shield until time runs out or the shield is depleted|*shield +35<br><br>3 sec.*|*shield +35<br><br>2 sec.*|*shield +50<br><br>4 sec.*||
|Flame Cape|3| Deals periodic damage every second to all enemies around.|*damage +2<br><br>duration of 10 sec.*|*damage +4<br><br>duration of 10 sec.*|*damage +6<br><br>duration of 10 sec.*||
|**Sacred Shield**|1|Immunity but can't attack or use spells.|||*duration of 1 sec.*|*duration of 2 sec.*|
|Cover|2|Block attacks coming from one direction can't attack or use spells.|*duration of 1 sec.*|*duration of 2 sec.*|*duration of 3 sec.*||
|Purification Slash|3|Deals basic damage + *Purified sword*(if active) damage + extra damage to all enemies on front.<br>Area of "3w X 1h"<br>Counts as basic attack.|*damage +10*|*damage +15*|*damage +20*||
|Purification Thrust|3|Deals basic damage + *Purified Sword*(if active) damage + extra damage to all enemies on front.<br>Area of "1w X 3w"<br>Counts as basic attack.|*damage +10*|*damage +15*|*damage +20*||
|Dash Slash|3|Dashes same distance and effect as normal dash + *Purified Sword*(if active) damage + extra damage to all enemies crossed during the dash.<br>Counts as basic attack and normal dash.|*damage +10*|*damage +15*|*damage +20*||
|Torment|2|Next 5 basic attacks have extra damage and a chance of stunning the enemy|*damage +2<br>stun 50% chance*|*damage +4<br>stun 50%*|*damage +8<br>stun 50%*||
|**Crematorium**|1|Deals periodic damage every second to all enemies in the room.|||*damage +6<br>duration of 10 sec.*|*damage +8<br> duration of 10 sec.*|


#### Sage Skill Tree

|Name|Uses|Description|Values LVL.1|Values LVL.2|Values LVL.3|Values LVL.4|
|-|-|-|-|-|-|-|
|Fotieros<br>(Sacred fire)|3|Deals damage to the first enemy.|*damage +20*|*damage +40*|*damage +60*||
|Tychaia<br>(Random)|3|Create a serie of projectiles that automatically follow the enemies.|*4 projectiles<br>damage 5 each*|*6 projectiles<br>damage 8 each*|*8 projectiles<br> damage 10 each*||
|Pneuma<br>(Breath)|2|Deals damage to all enemies in a row.<br> Area of "1w X 6h"|*damage +30*|*damage +50*|*damage +80*||
|Ekriksi<br>(Blast)|3|Places a fire ball that explodes after a few seconds. Can be pushed by Egeiro.<br>Area of "2w X 2h".|*damage +30<br>duration of 3 sec.*|*damage +45<br>duration of 3 sec.*|*damage +60<br> duration of 3 sec.*||
|Egeiro<br>(I raise, I project)|3|Pushes enemies from up to two tiles|*2 tiles away*|*3 tiles away*|*4 tiles away<br> Creates a wall for 4 seconds*||
||||||||
|Timoria<br>(Punishment)|3|A falling fire area that deals periodic damage every second to all enemies(and the player) standing on it.<br> Area of of "2w X 2h"|*damage +4<br>duration of 6 sec.*|*damage +8<br>duration of 6 sec.*|*damage +10<br>duration of 6 sec.*||
|Astrapi<br>(Lightening)|2|All enemies in the room get hitted by several lightening that stuns them|*damage +10<br>duration of stun 0.5 sec.<br> 1 every 1.5 sec.<br>3 times*|*damage +14<br>duration of stun 0.5sec.<br>1 every 1.5 sec.<br>3 times*|*damage +16<br>duration of stun 0.5sec.<br>1 every 1.5 sec.<br>4 times*|
|**Soteria<br>(Salvation)**|1|A projectile that stuns the first hitted enemy. After the stun, it deals damage to the enemy, if the enemy dies, it deals damage to all enemies around it.<br>Area of "3w X 3h"|||*6 sec. of stun<br>damage +100<br>Area damage +50*|*4 sec. of stun<br>damage +100<br>Area damage +70*|
|**Psyche<br>(Soul)**|1|Dashes backwards leaving the soul behind. All atacks are now casted from the player and the soul.|||*duration of 4 sec.*|*duration of 6 sec.*|

#### Inventory

## Entities

### Enemies

Common things along all enemies:
The enemies in this game start following the player once this one enters the room where those enemies are located.
Enemies collide with each other as well as with the terrain.

#### Minions

Minions are the common enemy that the player will encounter during a run, they are located in almost every room except the boss room.
There is a total of 8 different minions in the game.

Common things along all minions:
Their size is similar to the player.
They have small collision boxes adapting to its sprite.

#### Ghoul
![Ghoul](https://user-images.githubusercontent.com/44169046/157511085-ff2f010d-6639-40be-abf5-d7e7ab99d8b2.png)\
_Ghoul concept art_

**Description**\
This is the most basic minion of them all. It's a zombie like looking creature.

**Stats**

|Health|60|
|-|-|
|Shield|0|
|Armour|0|
|Damage|10|
|Attack speed|1/sec|
|Movement speed|3|

**Movement pattern**\
Follows the player using an A* pattern.

**Attack description**\
The Ghoul attacks the player when this one is located in a distance of 1 tile or less.

**Reward table**

|Parameter|Amount|Percentage|
|-|-|-|
|Soul|10|100%|

|Class|Item|Amount|Percentage|
|-|-|-|-|
|Revenant|Purified Sword|1|15%|
|Revenant|Purification Slash|1|15%|
|Revenant|NOTHING||70%|
|||||
|Sage|Fotieros|1|10%|
|Sage|Tychaia|1|10%|
|Sage|NOTHING||80%|

#### Cultist

![Cultist](https://user-images.githubusercontent.com/44169046/158012522-64f1a9ad-5515-4429-9688-bb55c1aad7b1.jpg)\
_Cultist concept art_

**Description**\
A person completely covered by a cloak. Uses fire balls to deal damage to the player from the distance.

**Stats**

|Health|50|
|-|-|
|Shield|0|
|Armour|0|
|Damage|20|
|Attack speed|0.5/sec|
|Movement speed|3|

**Movement pattern**\
Follows the player using an A* pattern.

**Attack description**\
The cultist attack are fireballs that only collide with the player and the terrain. Needs to be 8 tiles or less to attack the player, otherwise the cultist will need to get closer to cast fireballs.

**Reward table**

|Parameter|Amount|Percentage|
|-|-|-|
|Soul|10|100%|

|Class|Item|Amount|Percentage|
|-|-|-|-|
|Revenant|Purified Sword|1|10%|
|Revenant|Purification Slash|1|10%|
|Revenant|NOTHING||80%|
|||||
|Sage|Fotieros|1|15%|
|Sage|Tychaia|1|15%|
|Sage|NOTHING||70%|


#### Kaboom
![Ghoul](https://user-images.githubusercontent.com/44169046/157511085-ff2f010d-6639-40be-abf5-d7e7ab99d8b2.png)\
_Kaboom concept art_

**Description**\
Looks similar to the Ghoul, like a zombie, but in this case it is surrounded by flames and has it's skin completely burned.
This creature doesn't attack, only runs towards the player and when it gets closer enough it implodes dealing damage to every creature(including other enemies) around it.

**Stats**

|Health|40|
|-|-|
|Shield|0|
|Armour|0|
|Damage|50|
|Attack speed|0.75/sec|
|Movement speed|5|

**Movement pattern**\
Follows the player using an A* pattern.

**Attack description**\
Once this creature is 1 tile close to the player it will start the imploding animation that will take the attack speed time. If the player gets away before this time, the animation is cancelled and the creature keeps following the player.

The explosion of this creature deals damage also to other enemies. The damage of the explosion is the its damage Stat while the time of the animation is its attack speed. The are of the explosion is "3w X 3h".

|Class|Item|Amount|Percentage|
|-|-|-|-|
|Revenant|Flame Cape|1|15%|
|Revenant|Soul Shield|1|15%|
|Revenant|NOTHING||70%|
|||||
|Sage|Egeiro|1|15%|
|Sage|Pneuma|1|15%|
|Sage|NOTHING||70%|

#### Mini-Bosses

Mini bosses can appear at any level of the Run and there can be more the one on a level. Some of those bosses might be guarding the entrance to the next level while some might guard a precious chest or the Seal(A safe exit of the run).
Mini-Bosses are aimed to be easy to learn bosses that serve as way to prepare player for Run bosses. They also drop the best cards that the player can obtain.

Common things along all Mini-Bosses:
Once the player is in a fight with a mini-boss, the health of the boss is displayed as a bar on the top part of the screen.
This bosses have 1 to 2 mechanics/attack patterns and only 1 phase.

#### Seal Guardian

**Description**\
This boss is the guardian of the Seal rooms and only appears in this rooms. Defeating this boss will unlock the seal and allow the player get back to the hub for a certain amount of souls.


**Stats**

|Health|500|
|-|-|
|Shield|0|
|Armour|0|
|Damage|50|
|Attack speed|0.5/sec|
|Movement speed|2|
|Collision Box size|2x2|

#### Corrupted Purifier
![Corrputed](https://user-images.githubusercontent.com/44169046/158012192-bb82b718-04a1-43a2-938c-eb12ecfd95e7.png)\
_Corrupted Purifier concept art_

**Description**\


#### Run Bosses

This type of bosses are located on the third level of the Run and they are the final fight of this one. They have much more health than a Mini-boss and they are also harder to beat.

Common things along all Run Bosses:
Once the player is in a fight with a mini-boss, the health of the boss is displayed as a bar on the top part of the screen.

##### Eosphoros

#### Raven
![Raven](https://user-images.githubusercontent.com/44169046/158012800-4b5ed6ee-1005-41fc-8c9b-740affe84aad.png)\
_Raven concept art_

### Friendly Folk
|name|location|dialogue|
|-|-|-|
|NPC_01|HUB_Church|

## Map Drops and Materials

### Types of drops

## Maps

### Hub Map

### Map Generation
