***

# Index

- ## [Story Overview](#Story-Overview)
  - ### [Context](#Context)
  - ### [Story](#Story)
- ## [Game Pillars](#game-pillars)
- ## [Features](#Features)
  - ### [Camera](#Camera)
- ## [Game Flow](#Game-Flow)
- ## [Controls](#Controls)
  - ### [Keyboard](#Keyboard)
  - ### [Controller](#Controller)
- ## [Front-end of the game](#Front-end-of-the-game)
- ## [Player Characters](#Player-Characters)
  - ### [Metrics and Stats](#Metrics-and-stats)
     - #### [Revenant Stats](#Revenant-Stats)
     - #### [Sage Stats](#Sage-Stats)
  - ### [Skills and Upgrades](#Skills-and-Upgrades)
     - #### [Common Tree](#Common-Tree)
     - #### [Revenant Skill Tree](#Revenant-Skill-Tree)
     - #### [Sage Skill Tree](#Sage-Skill-Tree)
  - ### [Inventory](#Inventory)
- ## [Entities](#Entities)
  - ### [Enemies](#Enemies)
     - #### [Minions](#Minions)
       - [Ghoul](#Ghoul)
       - [Cultist](#Cultist)
       - [Placeholder03](#Cultist)
       - [Placeholder04](#Cultist)
       - [Placeholder05](#Cultist)
       - [Placeholder06](#Cultist)
       - [Placeholder07](#Cultist)
       - [Placeholder08](#Cultist)
     - #### [Mini-Bosses](#Mini-Bosses)
       - [Placeholder01](#Cultist)
       - [Placeholder02](#Cultist)
       - [Placeholder03](#Cultist)
       - [Placeholder04](#Cultist)
     - #### [Floor Boss](#Floor-Boss)
       - [Placeholder01](#Cultist)
       - [Placeholder02](#Cultist)
  - ### [Friendly Folk](#Friendly-Folk)
- ## [Drops and Materials](#Drops-and-materials)
  - ### [Types of drops](#Types-of-drops)
- ## [Maps](#Maps)
  - ### [Hub Map](#Hub-Map)
  - ### [Map Generation](#Map-Generation)

***

## Story Overview
### Context
![Catacombs1](https://user-images.githubusercontent.com/44169046/157414675-246b6bdf-4bce-4cc3-b5b6-566ccce0f1f7.PNG)

The game takes place in a huge catacomb where there is a town in the middle of it and everything else outside of this town is a huge maze. This maze is alive and constantly shifting form.
The town is the only safe space since everything else outside of it is infested with devil creatures. The town is not self-sustainable and requires people to journey into the maze to collect and gather all the resources that they lack.
In this town there is a set of gauntlets that someone found on a journey a long time ago. These gauntlets allow people wielding them to cast the same magic that the creatures of the maze have but for that it requires to consume the very own soul of those foes.
Only the people that adventure into the maze are allowed to carry one of those gauntlets.

### Story
![Catacombs2](https://user-images.githubusercontent.com/44169046/157415648-794e862f-0e8e-4fcf-a368-e32f645ec027.PNG)

The game starts with the protagonist waking up inside a room of an unknown stone structure in the dark and with a heavy and humid atmosphere. The protagonist doesn’t remember or know anything and after completely waking up he leaves the room.
Outside of the room there is a long and dark corridor with some candles, on one side a figure can be seen.It’s a figure of a man with a mage habit whose hood partially covers his face, the man is sitting on the floor while supporting he’s back on the wall. He’s carrying a staff and on one arm he has a strange glowing glove. The mage calls the protagonist and he slowly moves towards him, once close it can be seen how the man is vomiting blood from his mouth. Without hesitation the man tells our protagonist the direction he has to take to get to a safe place and asks him to carry with his staff along with a bag with herbs.

Following the man’s indications the protagonist moves along some rooms with obstacles until finally getting outside the structure. It is very dark and after some seconds once the eyes are used to dark, it can be seen how our protagonist is inside a gigantic catacomb with a town in the middle and what seems to be an enormous maze that is constantly shifting.
Once there our protagonist meets an old man that just by seeing the staff he immediately understands the situation. He only tells our protagonist to follow him because they don’t have much time until the maze “eats them”.

On arriving to the town, we see how this one is very unpleasant and morbid.


## Game Pillars
![GamePillars drawio (1)](https://user-images.githubusercontent.com/44169046/157423983-a5820b9b-2b55-4d3a-82d9-efdfbf525e6f.png)

## Features

## Game Flow
![Project2 gameflow diagram drawio](https://user-images.githubusercontent.com/44169046/157429406-dc83248e-6412-4e7d-ade0-e61608db4e06.png)
[Click this link for a better view of the image](https://user-images.githubusercontent.com/44169046/157429406-dc83248e-6412-4e7d-ade0-e61608db4e06.png)
## Controls
### Keyboard

### Controller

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
|Soul Energy|*Soul Energy is how mana is called in this game, it’s regenerated and regained only when killing enemies or taking some power-ups/items, it is a way to prevent skill spam and push the player to a more tactical gameplay.*|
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
|Soul Energy|60|
|Shield|0|
|Armour|20|
|Damage|20|
|Attack speed|0.75/sec|
|Movement speed|3|
|Dash speed|5|

#### Sage Stats

|Health|90|
|-|-|
|Soul Energy|80|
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
|Soul Energy(Mana)|*Increases total soul energy. Each upgrade increases the soul energy 5 points.*|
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

#### Inventory

## Entities

### Enemies

All enemies collide with other enemies.

#### Minions

Minions are the common enemy that the player will encounter during a run, they are located in almost every room except the boss room.
There is a total of 8 different minions in the game.

#### Ghoul
![Ghoul](https://user-images.githubusercontent.com/44169046/157511085-ff2f010d-6639-40be-abf5-d7e7ab99d8b2.png)\
_Ghoul concept art_

**Description**\
This is the most basic minion of them all.

**Stats**

|Health|60|
|-|-|
|Soul Energy|0|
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
|Mana energy|2|100%|

|Class|Item|Amount|Percentage|
|-|-|-|-|
|Revenant|Purified Sword|1|40%|
|Revenant|Purification Slash|1|40%|
|
|Sage||1|40%|
|Sage||1|40%|
|***ANY***|NOTHING||20%|

#### Cultist

#### Mini-Bosses

#### Floor Bosses

### Friendly Folk

## Drops and Materials

### Types of drops

## Maps

### Hub Map

### Map Generation
