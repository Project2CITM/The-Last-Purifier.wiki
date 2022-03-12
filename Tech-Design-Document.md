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
  - 3.2 - [Branching](#Branching)
  - 3.3 - [Naming convention](#Naming-convention)
  - 3.4 - [Class convention](#Class-convention)
  - 3.5 - [Function convention](#Function-convention)
  - 3.6 - [XML struct](#XML-struct)
  - 3.7 - [Performance budgets](#Performance-budgets)

- 4 - [Task List](#Task-List)
  - 4.1 - [Milestone](#Milestone)
  - 4.2 - [Timeline](#Timeline)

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

### UML
We have 4 important classes in the project to make the development process easier and smoother:
 - 1 Module:

![image](https://github.com/Project2CITM/Proyecto2/blob/main/img/wiki_img/TDD/Modules.png)
 - 2 GameObject:

![image](https://github.com/Project2CITM/Proyecto2/blob/main/img/wiki_img/TDD/GameObject.png)
 - 3 Scene:

![image](https://github.com/Project2CITM/Proyecto2/blob/main/img/wiki_img/TDD/Scene.png)
 - 4 GUI:

![image](https://github.com/Project2CITM/Proyecto2/blob/main/img/wiki_img/TDD/GUI.png)

### Branching

### Naming convention

#DEFINE: UPPERCASE

variable: camelCase

function: PascalCase, comments simple introduction

### Class convention
It manages itself, taking into account OOP thinking.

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

### XML struct

### Performance budgets

Stable 60fps

RAM < 50mb

Memory < 100mb

***

## Task List

### Milestone

### Timeline