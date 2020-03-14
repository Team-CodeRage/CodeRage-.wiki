Code Rage! Requirements Specification
Version 1.0
By Eric Sy, Sara Kim, and Yoojin Yang
February 17, 2020

Table of contents

1. Introduction	2
1.1 Project Overview	2
1.2 Definitions, Acronyms, and Abbreviations	2
1.3 Purpose, Scope, and Organization of this Document	3
2. Overall Description	3
2.1 Product Environment	3
Hardware	3
Legacy Software	3
People	3
3. Requirements	6
3.1 User Interface Requirements	6
Intro Page:	6
Prompt Selection Page:	7
Main Gameplay Page:	8
Settings Menu:	10
3.2 Functional Requirements	11
Priority Definitions	11
General System Requirements	11
Title Screen/Game Menu Requirements	12
One-Player Selection Screen Requirements	12
One-player In-Game Requirements	12
One-Player Results Screen Requirements	13
Two-Player Selection Screen Requirements	13
Two-Player In-Game Requirements	14
Two-Player Results Screen Requirements	15
Settings Menu Requirements	15
3.3 Security	15
3.4 Availability	15
3.5 Concurrency	15
4. Requirements Confirmation/Stakeholder Sign-Off	16
References	17


1. Introduction 
1.1 Project Overview

Code Rage! is a cross-platform multiplayer coding puzzle game where players work to complete simple coding prompts. The game incorporates an interesting mechanic where programs are broken into blocks of code (called CodeBlocks) that must be bought, then dragged and dropped into the correct order to create a working solution. Players must buy and arrange CodeBlocks in the correct order in a timely manner using minimal money in order to win. 

Code Rage! consists of two gameplay modes: one-player and two-player. Two-player mode adds an additional competitive factor where both players must compete for CodeBlocks in order to finish the coding puzzle before the other. “Attack blocks” can also be bought in this mode that hinders the opposing player from finishing their prompt. This application works to incorporate both entertainment and education as it pertains to basic coding.
1.2 Definitions, Acronyms, and Abbreviations
Term
Definition
Cross-Platform
Able to be used on different types of computers or with different operating systems.
GUI
Graphical User Interface
CodeBlocks
Code puzzle pieces that consist of tokens which can be used to build a functioning program.
Godot
The gaming engine used to create Code Rage!
GDscript 
A scripting programming language designed for the Godot gaming engine
OOP
Object Oriented Programming
WebGL 2.0 
WebGL is a JavaScript API for rendering interactive 2D and 3D graphics within any compatible web browser without the use of plug-ins.
WebAssembly
An open standard for running binary programs in browsers with near-native performance.



1.3 Purpose, Scope, and Organization of this Document 

The purpose of this document is to provide clear communication on what Code Rage! is and how it will function. All elements of the product have been specified and articulated through descriptions describing everything from the application’s environment to its software and system requirements. This document will be used to hold the set of detailed requirements that will serve as the basis for all future development efforts as it pertains to Code Rage!
2. Overall Description
2.1 Product Environment
Hardware
Recommended minimum hardware requirements for CPU are:
Operating System: Windows 10
Processor: Intel Core i5-6600K @ 3.5 GHz
Memory: 8 GB RAM
Graphics: NVIDIA GeForce GTX 1070 8GB
Hard Drive: 1TB (SSD or HDD)
Recommended minimum hardware requirements for android are:
0.5 GB of RAM (1GB or more recommended)
Android OS 4.2.2 or better
A screen resolution of 800x480
Recommended minimum hardware requirements for Apple devices are:
iPad 3 and higher or iPhone 5 and higher
More than 2.5 GB free memory space

Legacy Software
The application will rely on the following legacy software:
Cloud: The application will be put on a cloud server to do the heavy-lifting of making a multiplayer game. Google Cloud and AWS are recommended.
Web browsers: The game will be expected to run on web browsers with support for WebGL 2.0 and WebAssembly such as Chrome, Firefox, Internet Explorer.
Godot Game Engine: The application will be built using the Godot Gaming Engine to help with the main game features. Godot is a 2D and 3D, cross-platform, free and open-source game engine released under the MIT license. The development environment runs on multiple operating systems including Linux, macOS, FreeBSD, and Windows. Godot can create games targeting the PC, macOS, Linux, BSDs, mobile and web platforms.

People
Players: The people who will play the game
Developers: The people who will create the prompts and resolve any errors experienced by players













2.2 User Characteristics
The general profile for players consist of the following:
The ability to use a mouse and its input buttons
Proficient in english
Interest in learning or fostering their high-level coding logic
Coding knowledge of implementing data structures

2.3 Product Functions
The application will have the following main functions:
The application shall allow players to choose their game mode (one-player, two-player)
Players shall be able to personalize their gaming experience through setting options that control volume and font size
Players shall be able to select the prompt they want to play from a selection of prompts
Player data shall be saved locally, allowing players to access data from their previous attempts
Players shall be able to build solutions by dragging and dropping CodeBlocks
Players shall be able to purchase CodeBlocks with in-game currency
The application shall allow players to host, join, and leave two-player matches

2.4 Assumptions and Dependencies
The application relies upon the following assumptions:
The user will have a device with the minimal specifications mentioned in section 2.1
The user will have internet access
The user is familiar with programing concepts
The user is proficient in English

2.5 Constraints
The application will have the following constraints:
The program will be developed in GDscript, a programming language designed for the Godot gaming engine
The Godot gaming engine is highly supportive of OOP and discourages other programming techniques
The Godot development community
Web browsers need to support WebGL 2.0 and WebAssembly
Designed only for mouse-like input devices






3. Requirements
3.1 User Interface Requirements

Intro Page: 

The intro page interface currently consists of three buttons: The one-player button, the two-player button, and the settings button. 

The Settings Button:
Is indicated by the sprocket icon in the upper left-hand corner
On-click, the button shall take the player to the Settings menu

The One-Player Button:
Is indicated by the dark blue “One-Player” button
On-click, the button shall take the player to the Prompt Selection Page

The Two-Player Button:
Is indicated by the dark blue “Two-Player” button
On-click, the button shall take the player to the Prompt Selection page 
Once a prompt is selected, the player shall be taken into a virtual waiting lobby while the application searches for other players that want to play the same prompt 


Prompt Selection Page:

The prompt page provides information to players about the different prompts available to play, such as each prompt’s difficulty (indicated by the easy, medium, or hard GUI) and description. It is meant to help users navigate which prompt they want to play. This application also saves user information locally, such as how well they performed on a prompt previously.

The Back Button:
Is indicated by the dark blue button located at the bottom of the Prompt Menu
On-click, the player shall be taken back to the intro page

The Settings Button:
Operates identically to the settings button described in the Intro Page

The Prompt Menu:
The prompt menu shall be scrollable
The Star Rating GUI shall show users how well they did on a prompt previously
One star shall be given for correctly finishing a prompt 
One star shall be given for optimal time management 
One star shall be given for optimal money management
On-click, the player shall be taken to their chosen prompt’s Main Gameplay Page 




Main Gameplay Page:

The main gameplay page shall have three distinct sections: the store, indicated by the column to the left, the coding area, indicated by the matrix GUI in the middle, and the prompt, indicated by the column to the right. 

The Store: 
The store shall work as an assembly line where CodeBlocks are continuously moving downwards. The price of each block shall decrease as it moves lower in the store. 
CodeBlocks shall be bought on-click
The price of the CodeBlock at the time it was clicked shall be automatically subtracted from the player’s total money, shown at the bottom of the Store column
The player’s total money shall slowly increased throughout gameplay
Once bought (by either player in Two-Player), CodeBlocks shall become grayed out and unclickable

The Coding Area:
Bought CodeBlocks shall be able to be clicked and dragged into grids in the matrix

The Prompt Column:
The prompt column shall contain the instructions for the prompt as well as a sample output

The Submit Button:
Indicated by the green button located at the bottom of the Prompt column, the Submit button can be clicked once the player believes that their code is arranged in the correct order
On-Click, data such as the the total amount of money used by the player as well as how much time is left on the timer shall be collected and used to calculate the player’s results
The player shall then be taken to the results page

The Timer:
Indicated by the timer icon shown at the upper right-hand corner, the timer shall keep track of how much time the player has left to complete their CodeBlock arrangement
If the timer reaches 0:00, the game shall automatically end and send the player to the results page, regardless of whether or not the player is done.

The Pause Button:
Available only on One-Player mode, the pause button, indicated by the pause button on the upper left-hand corner, shall be able to be used to pause the timer during gameplay.
On-click, the button shall take the player to the Settings page.































Settings Menu:

The settings page serves to personalize a player’s gameplay experience

The Volume Slider
Allows players to adjust the volume of background music and sound effects

The Font Buttons
Indicated by the dark blue “small”, “medium”, and “large” buttons, these buttons allow the player to adjust the size of their font

The Back Button
Indicated by the bright pink button located at the bottom of the application 
On-click, it takes the player back to the page they were at when they clicked the Settings button











3.2 Functional Requirements
Priority Definitions
The following definitions are intended as a guideline to prioritize requirements.
Priority 1 – The requirement is a “must have” as outlined by policy/law
Priority 2 – The requirement is needed for improved processing, and the fulfillment of the requirement will create immediate benefits
Priority 3 – The requirement is a “nice to have” which may include new functionality
General System Requirements
Req #
Requirement
Comments
Priority
A2_1
The system shall allow for one-player and two-player.


1
A2_2
The system shall allow users to write programs via the arranging of codeblocks.


1
A2_3
The system shall discourage hardcoding by making it difficult via availability of blocks and in-game currency.


1
A2_4
The system shall allow developers to add prompts to the game.


1
A2_5
The system shall save user data locally via config files.


1
A2_6
The system shall provide a GUI that will allow the user to go to the setting menu, one-player menu, two-player menu, or see the tutorial.


2
A2_7
The system shall provide a GUI for gameplay that can handle one-player and two-player.


1
A2_8
The system shall provide a GUI for gameplay results for one-player and two-player games.


2
A2_9
The system shall provide a GUI that will allow the player to change the game setting.


2
A2_10
The system shall provide a GUI that will allow the player to host or join a two-player game.


1
A2_11
The system shall provide a GUI to show the selection of one-player prompts.


1





Title Screen/Game Menu Requirements
Req #
Requirement
Comments
Priority
A2_12
The system shall allow for the user to get to the settings menu from the game menu.


2
A2_13
The system shall allow for the user to get to the one-player selection menu from the game menu.


1
A2_14
The system shall allow for the user to get to the two-player selection menu from the game menu.


1
A2_15
The system shall provide a button for a tutorial and rules on how to play the game in one-player and in two-player.


2

One-Player Selection Screen Requirements
Req #
Requirement
Comments
Priority
A2_16
The system shall provide playable coding prompts with solutions of no more than 50 lines of code


1
A2_17
The system shall show progress of one-player prompts through a star ranking system


2
A2_18
The system shall allow for prompts to be ranked with stars based on the performance of the player on that prompt.


2

One-player In-Game Requirements
Req #
Requirement
Comments
Priority
A2_19
The system shall allow the player to pause the game during one-player matches


2
A2_20
The system shall have an in-game dispenser-like store that will provide the player with codeblocks.


1
A2_21
The system shall have an in-game currency system for buying codeblocks


1
A2_22
The system shall provide an in-game area for users to assemble and arrange their purchased codeblocks.


1
A2_23
The system shall allow the user to refund codeblocks for a fraction of the amount they were purchased at.


2
A2_24
The system shall provide an in-game button that will check the correctness of the player’s solution.


1
A2_25
The system shall determine if player solutions are accurate by checking their program’s code block order.


1
A2_26
The system shall allow for a variety of correct solutions by checking it against stored solutions.


2
A2_27
The system shall provide an in-game area to show the prompt and example outputs.


1
A2_28
The system shall provide obstacles in attempt to hinder the player’s performance.


3
A2_29
The system shall provide an in-game button to forfeit the match and return them to the one-player selection menu.


2

One-Player Results Screen Requirements
Req #
Requirement
Comments
Priority
A2_30
The system shall save the user’s progress after completing a game.


3
A2_31
The system shall display the results(player’s performance) of the match when the match is finished


2
A2_32
The system shall provide a button to return the user to the one-player selection menu.


2


Two-Player Selection Screen Requirements
Req #
Requirement
Comments
Priority
A2_33
The system shall allow users to join or host a game.


1
A2_34
The system shall have a button that allows the user to return to the title screen.


2
A2_35
The system shall allow the user to choose a game prompt.


1
A2_16
The system shall provide playable coding prompts with solutions of no more than 50 lines of code.


1
A2_36
The system shall have a button to start the game.


1
A2_37
The system shall only allow game hosts to start the game when there are 2 players.


1
A2_38
The system shall allow users to join and leave two-player games.


1
A2_39
The system shall allow game hosts to kick players from their game.


2
A2_40
The system shall have a button that will automatically find a game for the user to join.


2

Two-Player In-Game Requirements
Req #
Requirement
Comments
Priority
A2_20
The system shall have an in-game dispenserly-like store that will provide the player/s with codeblocks


1
A2_21
The system shall have an in-game currency system for buying codeblocks


1
A2_41
The system shall provide a shared store for two-players.


1
A2_42
The system shall synchronize the store when one player makes purchases.


1
A2_22
The system shall provide an in-game area for users to assemble and arrange their purchased codeblocks.


1
A2_43
The system shall allow each user to refund codeblocks for a fraction of the amount they were purchased at.


3
A2_24
The system shall provide an in-game button that will check the correctness of the player’s solution.


1
A2_25
The system shall determine if player solutions are accurate by checking their program’s code block order.


1
A2_26
The system shall allow for a variety of correct solutions.


2
A2_27
The system shall provide an in-game area to show the prompt and example outputs.


1
A2_44
The system shall provide an in-game button to forfeit the match and return them to the two-player selection menu.


3

Two-Player Results Screen Requirements
Req #
Requirement
Comments
Priority
A2_45
The system shall keep a record of the number of games a user has won.


3
A2_46
The system will determine the winner.


1
A2_30
The system shall save the user’s progress after completing a game.


3
A2_47
The system shall display the result of the match when the match is finished.


1
A2_48
The system shall provide a button to return the user to the two-player selection menu.


1

Settings Menu Requirements
Req #
Requirement
Comments
Priority
A2_49
The system shall allow the user to change the game volume.


3
A2_50
The system shall allow the user to change the size of the game font.


3
A2_51
The system shall allow the user to return to the title screen.


1
3.3 Security
The system shall have internet security and protect the users 
from cyberattacks while playing two-player games.
3.4 Availability
	The system shall be available on all devices with browsers 
supporting WebGL 2.0 and WebAssembly.
3.5 Concurrency
	The system shall handle concurrency of the in-game store between
two players and synchronize based on game events in .01 seconds.





4. Requirements Confirmation/Stakeholder Sign-Off

Meeting Date
Attendees (Name, Role)
Comments
02/12/2020
Eric Sy
Sara Kim
Yoojin Yang
Focused on understanding the original requirements and brainstormed GUIs
02/16/2020
Eric Sy
Sara Kim
Yoojin Yang
Brainstormed game logic and functionalities 
02/17/2020
Eric Sy
Sara Kim
Yoojin Yang
Documented and discussed project requirements.

























References
(n.d.). Retrieved from https://www.virtuix.com/support/minimum-and-recommended-pc-specifications-for-virtuix-developed-games/
Clash Royale: What kind of device do I need to play on Android?(n.d.). Retrieved from https://supercell.helpshift.com/a/clash-royale/?s=connection-performance&f=what-kind-of-device-do-i-need-to-play-on-android&l=en&p=web
Engine, G.(n.d.). Free and open source 2D and 3D game engine. Retrieved from https://godotengine.org/
Exporting for the Web¶.(n.d.). Retrieved from https://docs.godotengine.org/en/3.1/getting_started/workflow/export/exporting_for_web.html
Minimum Requirements iOS.(n.d.). Retrieved from https://support.ubisoft.com/en-GB/Faqs/000038653/Minimum-Requirements-iOS

