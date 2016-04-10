### Start the modified Minecraft client
* Download 1.8.8.mod.zip on the [release page](../releases)
* Unzip to the Minecraft's versions directory. On Windows OS it is at: %appData%/.minecraft/versions
![](https://raw.githubusercontent.com/minecraftkids/minecraftOpenMod/master/doc/tutorial/mcInstall.JPG)
* Launch Minecraft and create a profile using version 1.8.8.mod, and start the game with the profile

### Create a simple command in source code editor
* If Minecraft client is running, use Esc key to pause the game:
![](https://raw.githubusercontent.com/minecraftkids/minecraftOpenMod/master/doc/tutorial/mcPaulsed.jpg)
* Download sourceEditor.zip on the [release page](../releases)
* Unzip the content and open the mod/index.html file in any browser:

* Drag the following five elements onto the canvas:

* Construct the following Blockly logic on the canvas:

* The complete command contains two blocks, first one initialize the command name to "jumpOnce" and set the argument lengths to an empty list which means the command has no argument
* Now to install the command, click on the "Install command" button:

* Switch to the Minecraft client and notice the background chat message:

* To run the command, type "/.jumpOnce" on the chat line:

* You can use "/" and up arrow to repeat the command several times. You will notice each time you run the command, the player jumped once. 
* Congratulation you completed your first command!