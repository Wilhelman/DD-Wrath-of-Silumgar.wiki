## Introduction

### Purpose  

This Technical Design Document for D&D:The revenge of Usollip is set up to illustrates the technical approaches utilized to develop the game. Each aspect of the game is covered in its respective section, and each section is written by the students who are directly involved with the implementation of those elements. As such, each section is also subject to revisions and updates by said students. The document will change over time as the game is developed, an effort will be made to ensure that this document is altered to reflect the changes in the design of the game.
 
### Technical Goals  

D&D:The revenge of Usollip is intended to be a project that will be part of the portfolio of each member of the project team. The game will be a challenge to our technical abilities, our artistic abilities, and our ability to effectively manage our tasks over an abbreviated development cycle.
Aside, we have several goals for this project.
Create a fun game with a good playable experience from 0, only using the art of D&D: shadows over Mystara.
Incorporate a challenging but fun Artificial Intelligence system.
Create a procedural map generator in a general way to be used in other projects.

### Target Platform  

D&D:The revenge of Usollip will be written to run in PC with Windows, a list of hardware specifications:

 Minimum Requirements:  
                                                      
| Windows |                                                                             
| :--------: |                                                                       
| Windows 7 |                                                                        
| Pentium G4560 |                                                                          
| 32 MB Ram |
| No need |
| Mouse and keyboard or xbox controller |
| 200MB internal memory |

Recommended Requirements: 

| Windows |                                                                             
| :--------: |                                                                       
| Windows 7 |                                                                        
| Pentium G4560 |                                                                          
| 64MB Ram |
| SVGA graphics card(DirectX compatible) |
| Mouse and keyboard or xbox controller |
| 300MB internal memoty |

### Development Environment  

D&D:The revenge of Usollip will be written and developed on Visual Studio Community 2017, version 15.5.6.(I do not know if to put more).

### External Tools  

To develop D&D:The revenge of Usollip, a number of external tools will be used. Care has been taken that only tools that are available to us through license or freeware have been used. The external tool  being used are as follows:

	Art editing:  

        Aseprite version 0.9.5
	
	File sharing:  

        Github version 1.0.13     

        Documentation:  
  
        Google Docs
        Google Presentations
        Google Excel
	
### Development Team  

D&D:The revenge of Usollip is being developed by the Triggered Squid.
	
        Team Lead			García Subirana, Guillermo
        Code			Sánchez-Cortés Puerta, Alfonso
        Management			Gutiérrez Llenas, Ricardo
        Design			Tirado Fernández, Victor
        Art+Audio			Tarrés i Urbieta, Marc
        UI				Campamar Redol, Alex
        QA				Mourelo Montero, Manel
												
### Development Time 

D&D:The revenge of Usollip is scheduled to have a final deliverable build of the game available after 16 weeks of development, with the first playable version available after 5 weeks.

### Branches Policy

Branches Policy
We have planned to work in the same branch, since the tasks will be divided so that they do not interfere with another programmer

## Technical Overview

### Coding Guidelines

D&D:The revenge of Usollip is gone to be written in C++. We will not restrict the use of any feature of the c ++ standards.

### Naming Conventions

**Variables**: under_score.

**Classes**: ModuleIA.

**Functions**: GetPosition().  

**Enumeration**: enumDirection  

*We don’t use vertical alignment.  

*We use brackets in conditionals or bucles.  

*We use conditional or loops that open at the end of the statement and close in a line below the assignment.  

### Functions Headers

Function headers will be used to precede the definition of all functions in the .cpp files. Header files can have brief function descriptions listed next to the function declarations, but the full explanation of a function should appear once in the function header. This helps make updating the comments with updates to the code itself, an easier task.

![](https://github.com/Wilhelman/DD-Shadow-over-Mystara/blob/master/docs/functionsDefine.jpg)

### Data Layout  

We seek to save the game data and the configuration set by the player, for this we use xml.  
We store in configuration:  

*Framerate  
*Vsync value  
*Resolution  
*Fullscreen  
*Borderless  
*Fullscreen  
*File system path  
*Volume audio  
*Gui Folder  

### Libraries  
 
D&D:The revenge of Usollip use SDL and STL  

###  Performance Budgets 

We look for our game to run at 60 FPS on the minimum requeriments, but the time for each part not are established.
We will calculate the ms it takes for each module of our code  although is very early in the developement to determinante exact time.

###  Analysis Platform  

To make sure that our game goes to 60 FPS we will use [Brofiler](http://www.brofiler.com/)  

## Game Mechanics

### Player Class  

*Screen Position  
*World Position  
*Texture  
*Collider  
*An array of items  
*A string for player name  
*Struct abilities  
*Struct stadistics

### Level Class  

*Struct enemies  
*Struct decisions  
*Texture background  
*Input box  

## Main Loop  

The main loop consist of a state machine, each menu item will essentially lead to another game state

### Game States

![](https://github.com/Wilhelman/DD-Shadow-over-Mystara/blob/master/docs/wiki_sources/GDD_diagrams/game_life_cicle.png?raw=true)

### State Hierarchy  

The states of the machine, which lead to others are:  
**Main Menu:**  
 *New Game  
 *Continue  
 *Exit(close all)  
 *About  
 *Options  
**Options:**  
 *Main Menu  
 *Language  
 *Screen Options  
 *Volume  
 *Macros   
**Pause Menu:**  
 *Game  
 *Main Menu  
**Game:**  
 *Pause Menu

### In Game Loop  

![](https://github.com/Wilhelman/DD-Shadow-over-Mystara/blob/master/docs/wiki_sources/GDD_diagrams/gameplay_life_cicle.png?raw=true)  

**Step 1** PreUpdate():  

*Load new sprites if we needed.

**Step 2** Update():

*Calculate dt.  
*Do all logic.  
*Print all. 

**Step 3** PostUpdate():  

*if are necessary delete elements.

## Player Actions

**Use controller Keys**, player can navegate and select options:  
  
*In fight: select atacks options.  
*In map: can selec a place.

## File Formats  

For all the files that are not the executable we use the formats:  

*PNG : image    
*OGG : music  
*WAV : audio effect    
*TTF : fonts  

## Builds Creation  

We will create a build every 2 weeks to solve the critical bugs internally, we will also build some builds externally to teach the game on the dates:

* 15/4/2018, version 0.5 (Playable version whit base of game)   
* 13/5/2018, version 0.7 alpha (All gameplay)  
* 6/6/2018, version 1.0 gold (Game finish)  

### Version List

V0.2(Vertical Slice)

*Basic modules  
*Entity factory  

V0.3(Pre-Alpha)

*Map prototype  
*Combat  
*Enemies  

V0.5(Alpha)

*Skill tree  
*Inventory  
*Randomize map  

V0.7(Beta)

*Bosses  
*UI  

V1.0(Gold)

*Polish and fixing details

### Build Delivery Method  

To create the builds, at the beginning of the project we will do them manually, as we go forward we will use a tool for the automatic creation of builds. The game is developed using Visual Studio 2017, and aseprite for sprite creation. We will deliver the versions just mentioned using Github and Github Web, announcing the release on all of our social networks.






