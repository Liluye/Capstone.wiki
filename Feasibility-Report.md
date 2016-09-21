##Feasibility Report

###Software
We are using the Unity Game Engine to create our game. The decision to use Unity occured after a series of hands-on [[game engine reviews|Game Engine Reviews]]. Each team member has downloaded and installed it on the computers they will be using for development. Unity has been tested on each of these computers and works properly for what we want. Microsoft Visual Studio is also part of the Unity package so we have also tested to make sure that is working and running correctly on each member's machine. One member is using Linux so Microsoft Visual Studio is replaced with Monodevelop in that instance.

Our team plans on using a MySQL database and we chose to use MariaDB because it is free for us to use through the school. Mick has tested the database by accessing it, adding a table, deleting a table, and adding records. For the multiplayer networking several servers were [[reviewed|Server Reviews]], based on that information we are planning on utilizing the Unity UNet API or DarkRift for client and server sides. For DarkRift, plugins need to be written to connect the DarkRift server with our database, as well as dealing with asynchronous networking. We are still determining which solution will be the best for what we are trying to accomplish.

The team is using GitHub for our version control. Each member has installed it and ensured that it is working correctly. This will be used to hold all of our documentation, journals, and source code. We plan on using a branching scheme in GitHub to reduce merge conflicts and will review code before it is merged with the Master branch.

###Non Trivial Requirements + Solutions
* Create database
 * Use MySQL available through GVSU
* Connect game to database
 * Connect using Unity networking API or
 * Create DarkRift plugin for database connection
* Asynchronous Networking
 * Use Unity Low Level API (LLAPI) for asynchronous networking or
 * Use DarkRift Server and write our own plugin for asynchronous connections
 * [DarkRift Server Demo](https://www.youtube.com/watch?v=Bb-kiGPopZg)
* Creating game elements
 * Design level layouts
 * Use Free sprites
 * Design game mechanics
 * Design puzzles
 * [Potential item list](https://docs.google.com/spreadsheets/d/1HyDRF3GFOqncxPWQDp1Lo5gTS0-7gcwHpWsMep_jJnI/edit?usp=sharing)
 * [Unity animation demo](https://www.youtube.com/watch?v=R10pZi7XzF8&feature=youtu.be)
 * [Unity movement demo](https://www.youtube.com/watch?v=kSSn8Jomscw&feature=youtu.be)
* Enemy AI elements (If we implement)
 * Create a simple random direction move-for-move algorithm
 * [Enemy AI](https://www.youtube.com/watch?v=ETgYaD8xXiQ)
 * Use pre-existing AI algorithms
 * Create our own complex AI algorithm

###Initial Project Burn Down Chart

![initialprojectburndown](https://cloud.githubusercontent.com/assets/7062961/18617920/c4382c72-7da9-11e6-9211-071423b922fb.png)

Note: Week 0 is the Feasibility Study due date week

[Burndown Chart Excel Sheet](https://docs.google.com/spreadsheets/d/1L4wf26oGtBhVj6xI8me96UXVVtsq5CAGUnv3p_hzCnY/edit?usp=sharing)

###Sprint Breakdown

####Sprint 1
* Character Sprite 
 * Colliders (7 hours)
 * Animation & direction (13 hours)
* Decide what items to have (8 hours)
* Level Design
 * Basic level created (2 hours)
 * Colliders added (5 hours)
 * Tile designs (3 hours)
* Item Sprites (2 hour)
* Enemy Sprites (2 hour)
* Set up database (10 hours)
* Networking API work (20 hours)

####Sprint 2
* Level Mazes & puzzles (15 hours)
* Enemy Functionality (15 hours)
 * Collisions
 * Movement (change animation direction as sprite changes direction)
* Item functionality (10 hours)
* Character inventory (10 hours)
* Connect item database to game (7 hours)

####Sprint 3
* Enemy AI (20 hours)
* Sounds (15 hours)
 * Character
 * Enemy
 * Background music
 * Items
* Health (10 hours)
 * Character
 * Enemy
* Background level animation (15 hours)

####Final Sprint
* Project report (20 hours)
* Clean up code and integration (10 hours)
* Final debugging and testing (30 hours)
* User acceptance testing (10 hours)

###Division of Labor

* Sprint 1
 * April: Determine correct solution for networking and set it up
 * Brandon: Level Design
 * Mick: Set up database for items and notes
 * Molly: Character Sprite, Scrum master
 * Scott: Decide what items to include, item and enemy sprites
* Sprint 2
 * April: Connect item database to game
 * Brandon: Mazes & puzzles
 * Mick: Character inventory, Scrum master
 * Molly: Enemy functionality (animation and movement)
 * Scott: Item functionality (animation)
* Sprint 3
 * April: Sounds
 * Brandon: Background level animation
 * Mick: Enemy and character health
 * Molly: Enemy AI
 * Scott: Enemy AI, Scrum master

Overall we have decided to try to give everyone a chance to work with different aspects of the game. No one has worked with Unity in the past, so we are all starting off on similar levels. April will be doing most of the back-end networking work, as she has done the most research finding a server that will work best for us. She is also our GitHub guru and will help deal with any merge conflicts we do have. Brandon has shown interest in working with level design and creating puzzles and mazes for the initial level and any we create beyond that. Mick has worked briefly with and set up tables using our chosen database, so for the first sprint he will do that before moving on to game design with Molly and Scott. Each sprint will have a volunteer scrum master who will be in charge of making sure everyone is aware of their tasks for that sprint and keeping the team on schedule.

###Work Policy
Each team member shall make a final commit of the changes they have made at the end of each development session. This commit will occur whether or not they have finished what they are working on to ensure the other team members can see where each section of development stands at the start of each sprint. The plan will be to create blocks for each sprint that will integrate well together. Integration will occur at the end of each sprint and will be tested before work on the next sprint begins.