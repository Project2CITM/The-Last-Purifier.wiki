***

# Index
- 1 -  [Project Overview](#Project-Overview)
  - 1.1 - [What is the game about](#What-is-the-game-about)
  - 1.2 - [What are we looking for](#What-are-we-looking-for)
  - 1.3 - [Technical risks](#Technical-risks)
  - 1.4 - [Platform](#Platform)
  - 1.5 - [Project wireframe](#Project-wireframe)

- 2 - [GamePlay](#GamePlay)
  - 2.1 - [Game struct](#Game-struct)
  - 2.2 - [Player controller](#Player-controller)

- 3 - [Code Overview](#Code-Overview)
  - 3.1 - [UML](#UML)
  - 3.2 - [Naming convention](#Naming-convention)
  - 3.3 - [Class convention](#Class-convention)
  - 3.4 - [Function convention](#Function-convention)
  - 3.5 - [Code convention](#Code-convention)
  - 3.6 - [XML struct](#XML-struct)
  - 3.7 - [Performance budgets](#Performance-budgets)
  - 3.8 - [External Libraries](#External-Libraries)

- 4 - [Task List](#Task-List)
  - 4.1 - [Milestone](#Milestone)
***

## Project Overview

### What is the game about

This is a 2D Roguelike, the player wakes up in a town under a catacomb, and the game is about escaping from here. To do this, they have to go through the magical maze that is around the town.

### What are we looking for?

A dynamic random map system that can create any size map easily.

### Technical risks

The complexity of AI

Playability of random maps

Command pattern for player skills (cards)



### Platform

Windows 10 32/64bit

### Project wireframe
![image](https://github.com/Project2CITM/Proyecto2/blob/main/img/wiki_img/TDD/Project%20wireframe.png)
***

## GamePlay

### Game struct
![image](https://github.com/Project2CITM/Proyecto2/blob/main/img/wiki_img/TDD/Game%20Struct.png)
### Player controller
![image](https://github.com/Project2CITM/Proyecto2/blob/main/img/wiki_img/TDD/Player.png)
***

## Code Overview

We have based on this [template](https://github.com/raysan5/game_project_template) and made a modification to what works best with our project

### UML
We have 4 important classes in the project to make the development process easier and smoother:
 - Module:

![image](https://github.com/Project2CITM/Proyecto2/blob/main/img/wiki_img/TDD/Modules.png)
 - GameObject:

![image](https://github.com/Project2CITM/Proyecto2/blob/main/img/wiki_img/TDD/GameObject.png)
 - Scene:

![image](https://github.com/Project2CITM/Proyecto2/blob/main/img/wiki_img/TDD/Scene.png)
 - GUI:

![image](https://github.com/Project2CITM/Proyecto2/blob/main/img/wiki_img/TDD/GUI.png)

### Naming convention

```c
#define: UPPERCASE

class PascalCase{};

int camelCase;

//comments simple introduction
void PascalCase(){};
```
### Class convention
All class will manage itself, taking into account OOP thinking.

In this project, when you create a script in Visual Studio, it should have a structure like the following:
```c
#ifndef __EXAMPLE_CLASS_H__
#define __EXAMPLE_CLASS_H__

//You can create structures, enums or macros related to this class.

struct ExampleStruct{};

enum ExampleEnum{};

#define EXAMPLE_MACRO 10

class Example
{
   // Separate variable with functions to have more visualization
public:
   int publicVar = 5;
protected:
   int protectedVar = 4;
private:
   // IMPORTANT: Always initialize the variable value to avoid possible errors
   int* privateVar = nullptr;

public:
   // The less the better
   void PublicFunc(); 
protected:
   // If it will only be called by the children of this class, declare it as a protected
   void ProtectedFunc();
private:
   // If the situation allows, the function must always be private.
   void PrivateFunc();
};

#endif
```

### Function convention
The function must include the minimum necessary to achieve the objective.
If it receives any parameter, its use must be explained in the comment.
If it returns any value, it must also be explained.
The name of the function must present what this function does.

```c	
        /// <summary>
	/// This is example func, don't return anything
	/// </summary>
	/// <param name="a"> a variable that don't make sense </param>
	void ExampleFunc(int a);
```

### Code convention
```c
// Use of ternary operation in cases of changing a value of a number that depends on location
a = a < 5 ? 0 : 10;

//If you would only do one thing after an if, while or for, you can pass {}
if (a < 5) move=true;
while (a < 5) move=true;
for (int i = 0; i < 5 ; ++i) a++;
```

### XML struct

 - XML config: This structure allows us to easily load all the information necessary to initialize the engine and game. This struct is allowing to expand.

```XML
<config>
  <app>
    <title>PROJECT 2!</title>
​   <organization>UPC</organization>
  </app>

  <renderer>
    <vsync value = "true"/>
  </renderer>

  <window>
    <resolution width = "1280" height = "720" scale = "1"/>
    <fullscreen value = "false"/>
    <borderless value = "false"/>
    <resizable value = "false"/>
    <fullscreen_window value = "false"/>
  </window>

  <textures>
    <!-- Characters Example -->
    <Character1 width = "32" height = "32" layer = "1" orderInLayer = "3.0" scale = "0.5" path="Assets/textures/MainCharacters/character1.png"/> 
  </textures>

  <audios>
    <!-- Audio Example -->
    <Example path = "Assets/audio/fx/example.wav" volum = "15"/>
  </audios>

  <scenes>
  </scenes>

</config>
```

 - XML save: Save the state of the game to later replay the scene you were playing. This struct is allows to expand.
```xml
<game_state>

<!-- El mapa que hemos creado y sus informaciones  -->
	<Map>
		<ExampleTile positionX ="0" positionY = "7" isAcces = "true" tmxTileSet = "20"> 
	</Map>


<!-- Player informations -->
	<Player>
	</Player>

<!-- gameobjects in the scene and their statuses -->
	<GameObjects>
		<Enemies>
		</Enemies>

		<Obstacles>
		</Obstacles>

		<PowerUps>
		</PowerUps>

		<NPC>
		</NPC>
	</GameObjects>

</game_state>
```

### Performance budgets

Stable 60fps

RAM < 50mb

Memory < 500mb

### External Libraries

- Box2D: To simulate physics easily
- PugiXml: To facilitate the reading and writing of XML
- SDL: Base of our engine, to create a window.
- SDL_image: To load the images and use them in the game
- SDL_mixer: To load the audios and be able to use them in the game
- Optick: Tool to be used to optimize game performance

***

## Task List
### Milestone
We will use HacknPlan to manage tasks and timeline theme:
![Design sprint image couldn't load.](https://github.com/Project2CITM/Proyecto2/blob/main/img/wiki_img/ProductionPlan/sprint1.PNG)

Estimated development date: 

 - Design (_21/02/2022 -> 13/03/2022_)  

 - Vertical Slice (_13/03/2022 -> 17/04/2022_)  

 - Alpha (_17/04/2022 -> 15/05/2022_)  

 - Gold (_15/05/2022 -> 9/06/2022_)  

You can get more information at [Production Plan](https://github.com/Project2CITM/Proyecto2/wiki/Production-Plan)