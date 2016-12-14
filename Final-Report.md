## Final Report for The Adventures of Baldric

[Final Demo](https://www.youtube.com/watch?v=kZKEpqzUVI0)

[Final Presentation](https://docs.google.com/presentation/d/1VbQIfBoMvQJju2T4W9bV4u5QNsx1I8XuL2pk6Bciv7s/edit?usp=sharing)

### Abstract

The Adventures of Baldric is a top-down 2D asynchronous maze/puzzle game created using the Unity game engine. The goal of the game is to make it to the end of the dungeon by solving puzzles. There is also a social aspect in the form of notes. Players may leave notes for other players to assist them with puzzles or hinder them by leading them astray. They will also receive three notes from other players that are placed in the level at the beginning of the game. The game features three different items to assist in solving puzzles and three enemies with a variety of attacks that must be defeated to progress through the level.

This report consists of detailed accounts of our development tools, methods, experiences, and ethical considerations with a focus on our two technical innovations: Unity game engine and DarkRift server. First it discusses our usage of Unity and DarkRift in seven sections which cover the networking, notes, inventory, items, enemies and level design of the game. Then the group's ethical considerations are discussed, followed by a reflection of team dynamics.


### Introduction

The Adventures of Baldric is a top-down 2D asynchronous maze/puzzle game created using the Unity game engine. Players play as Baldric, a lone adventurer whose only goal is to walk through dungeons. No need to worry about treasure or boss fights, only surviving his adventure by solving puzzles and beating up enemies.

The game itself consists of one level comprised of nine different rooms, each room with a separate challenge, maze, or enemy to deal with. There are three enemies that a player could encounter: a zombie, a rat, or a skeleton, with three distinct functions or movements. Players can either avoid or fight the enemies with their sword to get past them and continue on in the level. Besides the sword, players have access to three items: a boomerang, a bomb, and a grappling hook, all of which are necessary for the player to be able to progress through the game.

To create a multi-player element in the game, players are able to leave notes to other people who will play in order to either help or hinder the other player's progress through the game. At the beginning of the level we connect to a database to retrieve a selection of hints left from other players and place them throughout the game. As the game goes on, players have the option to drop up to three notes that other players may find. 

This report contains the methods used and challenges experienced by the team while making The Adventures of Baldric using the Unity game engine and DarkRift server. This sections is divided into seven topics covering the networking, notes, inventory, items, enemies and level design in the game. It also discusses how we worked as a team and ethical considerations we kept in mind during planning and development.

### Technical Innovation

The Adventures of Baldric was created using two major tools, Unity and DarkRift, and the game itself can be divided into seven major categories: networking, notes, inventory, items, enemies and level design.

#### Unity

The Unity game engine was used to design The Adventures of Baldric.  Unity is a very powerful tool, it assists in certain tedious aspects of game design such as collision detection and sprite implementation.  We believe Unity struck a really nice balance between what it does for you and how much code it requires you to write on your own.  It took a while to get fully used to the Unity scripting system, but once a certain level of expertise is obtained the Unity engine can be very powerful and easy to work with.

#### DarkRift / Networking 

The asynchronous network was built using the DarkRift networking API, which is actually two APIs, one for the server side and one for the Unity client side. DarkRift was chosen for several reasons. First it was free up to twenty connections so it fit in the group budget. Second, it was designed to integrate with Unity. Finally, the server is set up to be fully customizable with plugins written in C#. There were many reviews commending DarkRift for its flexibility and stability, so in the end it was an easy decision.

The client connects to the server when the game starts and sends a request for item and note data from the database. The server queries the MySQL database for a random three items and notes, then sends that data back to the client. When the client receives the message from the server that it is finished sending data, it will disconnect then spawn the item and note sprites in the level. At the end of the level, the client gathers data on all the items left on the floor, then sends non-duplicate item data and note data to the server. When the server receives the data, it cleans the note strings for SQL injection, then places all the note and item data in the database. 

On the server side there are two plugins. One handles connections with the MySQL database and the other deals with network connections with the client. There is also a DataPacket object that contains all the information for notes and items and is passed between the server and the client. On the client side, most of the networking is handled by the Network Manager script.

The networking was challenging in some ways and surprisingly easy in others. Since the DarkRift API and Server are the work of a single person, some of the documentation was lacking. It took some time to figure out what was handled by the server and what had to be handled by a plugin. Plus, since there are two different APIs getting them to work together was unexpectedly complicated. On the other hand, the server dealt with all the multi-threading and packet dropping so that was not even a worry. Figuring out how to get both the DarkRift server and Unity to use my DataPacket object was troublesome. For a while, the packets were only recognized about half the time and it took some work to determine why.

####Notes

The note system in The Adventures of Baldric is kept pretty simple. When the game begins, three random notes are pulled from the database and placed in the level. They spawn in the same location they were left by a previous player. When Baldric runs over a note, the game pauses and a note popup appears. When the popup is closed the note sprite disappears from the level. To leave a note, just press the note icon on the side of the screen under the inventory. The game pauses and a note interface appears so the player may leave a note. Three notes may be left per play through. Once all three notes are saved, the button becomes disabled. When the level is finished, any notes that are left by the player are sent to the database.

Somehow planning for the notes interface was missed when we created our burndown chart. We made it to our final sprint and nobody had worked on the graphic popups although all the networking code was in place to handle the notes. Everybody knew we wanted to have this ability to pass notes between players but it slipped through the cracks when it came to implementing it. It did get finished on the last sprint and it turned out well, but its an example of something we could have planned better.

#### Inventory system 

The inventory system was built to be a simple 3 slot inventory system. It was originally going to allow stackable items but this was scrapped when we realized we weren't going to have enough items implemented in the game to make this a reasonable feature. The Inventory has a green box around the top inventory item which highlights which item is equipped. To equip an item you slide the item to the green inventory slot. Drag and drop was also implemented into the inventory system. You can drag an item from one slot to another and if the slot is empty the item will be placed in that slot. If the slot has an item in it, it will switch the two items around. If the item is dropped outside of an inventory slot it will move back to the slot it was in originally. All of the inventory system functionality was written using C# scripts. We wanted to implement a drag and drop functionality that would allow the player to drop items on the map but we didn't complete that. We also wanted to be able to pick up items and have them added to the inventory, which also did not get completed.

#### Items

The item system in The Adventures of Baldric was designed with inspirations from the Legend of Zelda: A Link to the Past.  There is a basic sword attack along with three unique "special" items: the boomerang, the bomb and the grappling hook.  All item functionality was written using C# scripts, each having their own unique aspects.  For example, the player object is in constant communication with the boomerang object.  On every update frame the player script updates the boomerang script on where its current location is so the boomerang can return to the player's hands.

#### Enemies

There are three different enemy types in the game: the zombie, the rat, and the skeleton. Each enemy has a different functionality to interact with the player and the environment, written using C# scripts like the rest of the Unity assets. All enemies will reduce the player's health by 1. 

The zombie chases the player by using the current location of the player updated every frame. The zombie will face in the general direction of the character by determining where the player is in relation to itself using x,y coordinates. Unlike the zombie, the rat does not use the player's location at all. It moves randomly based on a random integer generator, changing direction when a counter hits a certain value. If the rat collides with the environment, it will update and move in a new random direction. Both the zombie and rat can be fought off and killed with the sword held by the player.

Finally, the skeleton remains stationary while shooting flames at the player. When hit, the player will lose a heart. The skeleton and the flame are actually two separate prefabs with two different C# scripts. The skeleton itself will rotate to face in the general direction of the player, while the fire will move towards the location the player was at when it started its movement. If the fire hits the player, gets too far away from the skeleton, or hits the location that the player was at, it will reset to its original position, ready to be shot again.

#### Level Design

The stage featured in the demo consists of 9 equally sized rooms. Each room has its own puzzles or obstacles. Most puzzles were designed as ways to learn more about Unity and test the limits of the engine. This provided an excellent way to learn about scripting. One difficulty was managing what interactions were handled in which script; for example, the camera and on-screen health are altered in the player character script but pushing boxes is handled by a script shared by all boxes. 

### Software Engineering Code of Ethics and Professional Practice Issues

#### 1.01. Accept full responsibility for their own work.

Our team created a division of labor in the beginning of the semester in order to split up work as evenly as possible across the entire group. Each team member worked on their tasks, but we were willing to admit when we were not able to accomplish the task in its entirety and we were willing to ask for help from teammates when we got stuck. 

#### 3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.

At the beginning of the project, our team had the ultimate goal in mind of completing the game with all of the functionality and features listed in our feasibility study and prospectus. As we began working on the game, we realized that some of these goals were not feasible in the time frame given. Because of this, we chose to scale back the scope of our project in order to produce a working game. Included in functionality we had to scale back on is item dropping and picking up and creating multiple levels at increasing difficulty.

#### 3.09. Ensure realistic quantitative estimates of cost, scheduling, personnel, quality and outcomes on any project on which they work or propose to work and provide an uncertainty assessment of these estimates.

We tried to split our working time between the four sprints, trying to make the work load even for each sprint. However, we did not take into account that the third sprint was a week shorter than the other three and we scheduled the most work during that sprint. It would have helped us to have done out time calculations based on how many weeks each sprint spanned, especially as our expect work time expanded beyond our original estimates.

#### 3.10. Ensure adequate testing, debugging, and review of software and related documents on which they work.

During each sprint, team members were encouraged to thoroughly test their code before we integrated it all together. To do this, for most of the project we worked in different projects to avoid issues between everyone's code. However, by doing this we had to plan time during in-person meetings to integrate code together and test that all the scripts worked with each other without error.

#### 5.04. Assign work only after taking into account appropriate contributions of education and experience tempered with a desire to further that education and experience.

Going into the project, none of our team had worked with Unity before, so it was difficult to determine where each member would fit best. For each sprint, we tried to make sure team members would not be stuck doing the same tasks as they had in the previous sprint. This forced us each to learn different parts of the engine, giving us all fairly in-depth experience with Unity 2D.

#### 7.03. Credit fully the work of others and refrain from taking undue credit.

All of the sprites used were freely available from content creators for use in projects such as ours. We also used music from a group member's friend, who gave permission and was credited in our final presentation.

#### 8.03. Improve their ability to produce accurate, informative, and well-written documentation.

For each sprint, we switched who was tasked to be the scrum master. This position had the responsibility of putting together the sprint report by collecting information from each team member on how they felt the sprint went. Through this, we were required to document our accomplishments or faults for each sprint, regardless of whether we were the scrum master or not. We also made sure to comment all of our scripts, which made it easier to go back and figure out the best places for changes to be made within the code for future work.

#### 8.04. Improve their understanding of the software and related documents on which they work and of the environment in which they will be used.

Every team member had the opportunity to work with Unity, a tool which none of us had experience with before this project. It was a valuable learning experience, but also required a lot of research before we could even begin on the game. In our first sprint and some of the time before it, we had to account for time spent learning Unity in our burndown chart calculations. Allowing for this time gave the team the opportunity to learn and prepare for each sprint.

### Teamwork Reflection

Overall, we feel that we worked well as a team. We were able to communicate our ideas effectively and work through issues together. During the first three sprints, we chose to use email as our main method of communication outside of in-person meetings. However, during our final sprint, we switched to using Slack, which we wish we had done earlier. By using Slack, it was easier to quickly communicate with one another by sending quick messages rather than entire emails and having to deal with email threads. It was easier to direct messages toward one specific group member and still have everyone else see it without having to send a Reply All as an email.

As a team, we had trouble with GitHub due to issues with Unity during the first sprint. Along with GitHub problems, for most of the semester we were working in different projects and scenes within Unity, which made it harder to combine our parts into a completed project at the end of each sprint. We eventually overcame this and used our group meetings as an opportunity to integrate the different pieces of the project we were working on.

### Conclusion

Many of the major obstacles we ran into during the course of the project were caused from our inexperience with Unity in the beginning of the semester.  Several of the Unity related issues we encountered included: object to object communication, instantiating objects from scripts, animation and movement and visibility layers.  

During the first sprint, we overestimated how much time would be necessary to complete our initial tasks within Unity and this gave us a false sense of confidence going into the second sprint. We underestimated a few of our tasks during this sprint and had to continue working on them into the next sprint even though this was off schedule. Because of this, we had to reevaluate what we could accomplish with the time we had left.

Another problem we ran into in the beginning of the semester was dealing with GitHub and Unity.  Initially we had several merge conflicts due to members of the group working on the same binary type files.  This resulted in the only resolution of the conflict to be either take the current version of the file or to overwrite it with the new one, which resulted in lost work either way.  From there we expanded our .gitignore file, which caused different problems.  One of the suggested .gitignore extensions was .meta for Visual Studio.  This caused issues because .meta files were required to be on version control for Unity, so a lot of required files were not properly being saved to version control.  From there we separated our game into several different folders in which we could work on individual aspects without fear of merge conflicts.  This did cause manual integration issues, such as not copying over parts from certain scripts completely, which resulted in broken functionality until the issue was realized.  In retrospect we believe it would have worked best to keep scripts and other text based files in a shared part of the repository and done conventional merge resolution if any occurred, that way there would be no possibility of incomplete scripts upon integration.

Although we did not completely finish all of our goals, we still managed to create a working game. However, we believe that with more time, we would have been able to accomplish everything we set out to do in the beginning of the semester, giving us the chance to add more functionality and features to the game.