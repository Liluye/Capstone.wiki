##Feasibility Report

###Software
We are using the Unity Game Engine to create our game. Each team member has downloaded and installed it on the computers they will be using for development. Unity has been tested on each of these computers and works properly for what we want.

Microsoft Visual Studio is also part of the Unity package so we have also tested to make sure that is working and running correctly on each member's machine. One member is using Linux so Microsoft Visual Studio is replaced with Monodevelop in that instance.

Our team plans on using a mySQL database and we chose to use MariaDB because it is free for us to use through the school. Mick has tested the database by accessing it, adding a table, deleting a table, and adding records.

The team is using github for our version control. Each member has installed it and ensured that it is working correctly. This will be used to hold all of our documentation, journals, and source code.

For the multiplayer networking we are planning on using the Unity Unet API for client side and it will connect to a DarkRift server.

###Non Trivial Requirements
* Create database
 * Use mySql available through GVSU
* Connect game to database
 * Unity server
* Asynchronous Networking
 * Write our own Asynchronous logic or
 * Use Darkrift API
* Creating game elements
 * Design level layouts
 * Use Free sprites
 * Design game mechanics
 * Design puzzles
* Enemy AI elements (If we implement)
 * Create a simple random direction move-for-move algorithm
 * Use pre-existing AI algorithms
 * Create our own complex AI algorithm

###Initial Burn Down Chart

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
* Darkrift API plugins work (20 hours)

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
 * April: Darkrift API plugins, writing plugins for server
 * Brandon: Level Design
 * Mick: Character Sprite
 * Molly: Set up database for items and notes, Scrum master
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

###Work Policy
Each team member shall commit the changes they have made at the end of each development session they have rather the work they were doing is finished or not to ensure other team members can where each section of development stands and does start on a section that is currently being worked by someone else. The plan will be to create blocks for each sprint that will integrate well together. Integration will occur before each sprint and will be tested at this time.