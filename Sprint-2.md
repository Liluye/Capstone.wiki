###Sprint 2 report for The Adventures of Baldric (Prepared by Mick Lautenbach)

####Progress Reflection:
* Sprint 2 went well overall. The team as a whole did not accomplish everything we set out to accomplish for this sprint. Some of the items on our sprint log took longer than expected.
* As a team we are still working well together and everyone is willing to attend meetings, be on time, and prepared.
* We are still struggling with implementation. No one knows how to integrate the project together and everyone is trying to finish their individual sections.We have integrated small pieces together but have not yet tried to integrate everything. We did research how Unity projects are implemented in a professional setting where many developers are working on it together. Based on that research we are using less scenes and more prefabs, trying to make packages of prefabs that can be pulled together with more ease.
* The inventory system is taking a lot longer than was anticipated. We didn't understand everything that would be needed to implement an inventory and underestimated quite a bit.
* The amount of work necessary to get the DarkRift server and Unity client communicating was more than expected. This means that it is not yet performing a database query, and sending the data to the client like initially planned.
* The following is what has been completed and/or worked on this sprint:
 * Darkrift Server - [ClientConnector plugin, ](https://github.com/Liluye/Capstone/blob/master/DarkRift/ClientConnector.cs) [NetworkManager script](https://github.com/Liluye/Capstone/blob/master/Network/Assets/network/scripts/NetworkManager.cs)
 * Inventory - [json database, ](https://github.com/Liluye/Capstone/blob/master/Inventory/Assets/inventory/StreamingAssets/Items.json) [Item database, ](https://github.com/Liluye/Capstone/blob/master/Inventory/Assets/inventory/Script/ItemDatabase.cs) [Inventory](https://github.com/Liluye/Capstone/blob/master/Inventory/Assets/inventory/Script/Inventory.cs)
 * Item mechanics
 * Level Creation and design
 * Enemy and simple enemy AI

####Problems Encountered:

#####April
* The default setting for DarkRift server does not allow for communication directly with the server. Instead it is used to take in information from one client and send it to all the clients. A plugin had to be written so that the server intercepts the data, decodes it, and makes a database query instead.
* The main issue with getting the client and server to communicate is there are two DarkRift API's, one is for the server and the other is for the client. There are completely different classes and methods in each, so getting them to understand each other can be difficult.
* Since DarkRift is a project with only one developer designed for Unity only, there aren't many code examples available to work off of. The only examples I could find used the default settings on the server. It is nice that there is a very active community or I would be in trouble.

#####Brandon
 * Unity's built-in physics engine was a hassle at first, but with simple scripting everything came together nicely.
 * Implementing level puzzles that use items was similarly easier than anticipated.
 * I learned how to use the Git shell commands on Windows because difficulties with the GitHub interface wasted time.

#####Mick
* Deciding how to implement the inventory system. For example, what datatypes to use.
* Setting up the UI and hierarchy correctly and calling them correctly to ensure items went into item slots. Calling the correct parents and children at the correct time.
* Had issue of converting json data to correct object type. After multiple hours found out it was due to a missing quote in the .json database file.
 * [json database](https://github.com/Liluye/Capstone/blob/master/Inventory/Assets/inventory/StreamingAssets/Items.json)
* Had difficulties figuring out how to ensure correct image went into the correct inventory slot. 

#####Molly
* Figure out how to fix is at what point the enemy resets when the player leaves the room.
* Integrating each team member's parts of the project with everyone else's
 * Understanding prefabs
 * GitHub issues (having to go back and redo parts of the project I'd already done)

#####Scott
* Underestimation on time requirements
* Difficulties on several aspects such as such as:
 * Figuring out linear interpolation to allow for the correct boomerang movement path
 * Suppressed collision on bombs (before explosion) and re-triggering collision detection for a split second before destroying the object
 * Integrating everything with the character

####Projected Progress:
* We under estimated the time we needed to finish the tasks for sprint two so we will be finishing working on those tasks and then continuing onto the tasks that we had planned for sprint three.
* For Sprint Three, we will be working on the following:
 * Finish Inventory System
 * Finish Networking System
 * Character and Enemy Health Bars
 * Game and Graphic sounds
 * Improving upon AI

####Updated Burndown Chart:
![s2_burndownnew](https://cloud.githubusercontent.com/assets/15160685/19869652/9f639516-9f83-11e6-8164-d288bdf5e3e9.PNG)

####Demos:
[Items Demo](https://www.youtube.com/watch?v=49_fK-lhbzk)

[Network Demo](https://youtu.be/jFex-5Z3JdI)

[Inventory Demo](https://youtu.be/W_I0xkDDxZY)

[Enemy Demo](https://www.youtube.com/watch?v=5K3rKmSqyGs)

[Level Puzzles Demo](https://youtu.be/az5-g6nLUIk)

####Conclusion:
We feel like we are still working well as a team. For this sprint we came across more issues and under estimated times more so we didn't get everything completed that we wanted completed. We will finish the issues from sprint two before moving onto items for sprint three. Integration seems to be one of the more difficult things we are coming across but we have time set aside between sprint three and the final report to make sure everything gets integrated.