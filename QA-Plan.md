In this section that talks about the Quality Assurance (QA) plan, we will be explaining the workflows, the tools, and the methods that the “Black Pearl Games” team used during the pre-production, alpha and beta phases of our project. 

***

# Index

- 1 -  [Productions Workflows](#production-workflows)
  - 1.1 - [Pre-Production](#Pre-Production)
  - 1.2 - [Production](#Production)
  - 1.3 - [Post-Production](#Post-Production)
- 2 - [Tools Used](#Tools-Used)
  - 2.1 - [GitHub Issues](#GitHub-Issues)
  - 2.2 - [Optick](#Optick)
- 3 - [Milestones delivery protocol](#Milestones-delivery-protocol)
  - 3.1 - [Internal](#Internal)
  - 3.2 - [External](#External)
- 4 - [Bugs](#Bugs)
  - 4.1 - [Testing & Reporting Workflow](#Testing-&-Reporting-Workflow:)
  - 4.2 - [Bug Report Template](#Bug-Report-Template:)
  - 4.3 - [Template description](#Template-description:)
  - 4.4 - [Labels for bug reports](#Labels-for-bug-reports:)
  - 4.5 - [How to Prevent Bugs](#How-to-prevent-bugs)
- 5 - [Process for Quality Assurance](#Process-for-Quality-Assurance)
  - 5.1 - [Internal QA](#Internal-QA)
  - 5.2 - [External QA](#External-QA)
  - 5.3 - [External QA workflow](#External-QA-workflow)

***

## Production Workflows

### Pre-Production
<p align=justify>
For the first phase of the project development, we had the time to gather all the necessary documentation. We came up with a roguelike game idea, established it through a few meetings with the team. Then, we started cleaning the programming template that we were going to use and left it all prepared.
</p>

#### Workflow:

 *  One meeting every Saturday to see how it’s going.

### Production

<p align=justify>
For the second & third phase of the project development, we are going to start on March 14th. During this phase, our objective is to let the player enjoy the game with the minimum, in other words, to have finished the design of the game, programmed all the main mechanics of the game, that way, it will provide a wide view of all the project. 
As for quality assurance, the QA manager and the team must start with the testing.
</p>

#### Workflow:

 *  Two meetings every week
 *  A testing session every Saturday afternoon

### Post-Production

For the last phase of our project development, we will start on May 15th. During this stage, we will try to focus on QA to polish and fix every bug/mistake in the game.

#### Workflow:

 *  Two meetings every week
 *  Testing session each day  

***

## Tools Used

### GitHub Issues

The tool we will use for reporting bugs is GitHub issues. 
The main reason is that it is very useful and easy to use and learn.

![image](https://user-images.githubusercontent.com/79161178/156403052-bafdc198-1fa3-4f39-9741-07a574c7acfd.png)

 To report a bug, just press the green “New Issue” button and fill the issue template by following the bug report template.

### Optick

![image](https://user-images.githubusercontent.com/79161178/156404204-58040c31-70e7-44b4-8116-e5b640322540.png)
<p align=justify>
Optick is a super-lightweight C++ profiler for games. It will tell us the space (memory) or time complexity of a program, with that in mind, it will let us know how optimized our program is or where we should focus on, to upgrade the performance of the project.
</p>

***

## Milestones delivery protocol

### Internal:
<p align=justify>
We will meet every Saturday, and a build will be made every Friday. 
In the Saturday session, a QA test will be made by X members of the team and the QA manager. This session may last from 1 to 2 hours. In these sessions, we will test all the implementations uploaded onto the project through internal or external testing. 
</p>

### External:

The week before a milestone, the team must focus on the QA to do this it would be perfect if the group could stop adding assets, etc. That way, the team could test and polish without any rush.

 *  Vertical Slice: What do we expect to do on this milestone ?

     *  Due date: April 17th		
     *  Have enough content to give the player an idea of how the game is going to be.

 *  Alpha: What do we expect to do on this milestone ?

     *  Due date: May 15th
     *  Finish the remaining content related to the game.

 *  Gold: What do we expect to do on this milestone ?

     *  Due date: June 9th
     *  Polish & testing the game.

***

## Bugs

### Testing & Reporting Workflow:

![image](https://user-images.githubusercontent.com/79161178/156413475-3a142911-c1b1-487c-a86e-9ead0563ab7b.png)
<p align=justify>
This workflow explains the process our group has followed when a bug is found. The first step is to check if we already solved it before, if not we define an issue through the tool GitHub issues following the bug reporting template. After defining, the issue will be assigned to a member, and when that member solves that bug, it should be tested. Once the testing is done, the tester will determine if that bug is fixed or not. If it isn't, that issue will be reopened, and we will have to try again.
On the other hand, if the tester determines that it is fixed, the method used to fix that bug will be written on a document.
</p>
We have chosen this workflow because it allows us to not commit the same mistakes with the bugs and settle them down as soon as possible.

### Bug Report Template:

![image](https://user-images.githubusercontent.com/79161178/156417079-2dcdc998-7a73-4c67-a4e5-81b90bf7f173.png)

### Template description:

 *  Title: a few words describing the bug.

 *  Bug type: 
    *  GameBreaker
    *  Classic: Something not working as intended
    *  Aesthetic: Art/audio doesn’t work as it should do

 *  Step by step: When the bug source is unknown, explaining the procedure is needed in order for the member fixing to recreate it.

 *  Expected behaviour: what was supposed to happen in the game.

 *  Bug Frequency: How many times that bug occurs during a playthrough.

 *  Possible solutions: if someone has an idea of how to solve it, but doesn’t have the time to do it.

### Labels for bug reports:

![image](https://user-images.githubusercontent.com/79161178/156419261-ff4b5e61-b5bb-4476-b3d7-2634cb48e301.png)


 *  GameBreaker(GB): The bug breaks the game.

 *  Classic(CL): Something not working as intended.

 *  Aesthetic(Aes): Art/audio doesn’t work as it should do.

 *  Priority(Prio): The bug has priority.
 
 *  Not a Priority(NPrio): The bug has no priority, so it can be left until other bugs fixed.

 *  Fixing: The bug is being fixed.

 *  NeedTest: The bug is theoretically fixed, but it should be tested.

 *  Testing: The bug is being tested.

 *  Fixed: The bug has been tested and fixed.

 *  Duplicated: This issue already exists.

 *  Help Wanted: Extra attention is needed.

 *  Documentations: The documentation of the bug need an improvement.

### How to prevent bugs

In order to avoid the maximum number of bugs possible our team has used a few techniques:

 * Testing our code regularly, test,test and test through the week to fix them more easily than if they were found in the later stages of development.

 * Making commits everyday, avoid using huge commits.

 * Pushing small commits of 5 to 10 changes, that way it will be easier to track down bugs and problems that might appear during development.

 *  Keep the code simple.

***

## Process for Quality Assurance 

### Internal QA 
<p align=justify>
Like it’s said on this document, a QA test session will take place on Fridays.
If it’s a week before a milestone, this test session could group the whole team, and it might last more than usual.
During these sessions, every bug found will be reported in GitHub issues in the way that it is explained in the previous segments.
After the session, the QA Manager will be the duty manager and will revise that every bug is well-defined.
</P>

### External QA
<p align=justify>
We will let an external person of the project test our product. The external tester will play the game differently than the team, so it will give us a bit of feedback. Meanwhile, the tester is playing, a few members of the team will have to keep an eye on the play to ensure nothing is missed, and the game is fun as intended.
This tester would have to be sincere. Furthermore, the team must decide if the tester is a suitable person for doing the quality assurance.
</P>

### External QA workflow

![image](https://user-images.githubusercontent.com/79161178/156417870-9a4e6be1-7b80-466e-90f3-64b4d52a92a0.png)