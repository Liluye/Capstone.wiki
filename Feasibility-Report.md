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
 * Colliders
 * Animation & direction
* Decide what items to have
* Level Design
 * Basic level created
 * Colliders added
 * Tile designs
* Item Sprites
* Enemy Sprites
* Set up database

####Sprint 2
* Level Mazes & puzzles
* Enemy Functionality
 * Collisions
 * Movement (change animation direction as sprite changes direction)
* Item functionality
* Character inventory
* Connect item database to game

####Sprint 3
* Enemy AI
* Sounds
 * Character
 * Enemy
 * Background music
 * Items
* Health
 * Character
 * Enemy
* Background level animation

####Final Sprint
* Project report
* Clean up code
* Final debugging and testing
* User acceptance testing

###Division of Labor

###Work Policy
Each team member shall commit the changes they have made at the end of each development session they have rather the work they were doing is finished or not to ensure other team members can where each section of development stands and does start on a section that is currently being worked by someone else. The plan will be to create blocks for each sprint that will integrate well together. Integration will occur before each sprint and will be tested at this time.