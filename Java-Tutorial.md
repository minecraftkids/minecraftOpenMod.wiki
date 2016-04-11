### Setup IDE
You can use any Java IDE for this project. There is no third party dependencies out side of JRE. 
If you are interested in using the popular [Eclipse](https://eclipse.org/)/[Gradle](http://gradle.org/) setup:
* [Install Gradle Plugin](https://github.com/eclipse/buildship/blob/master/docs/user/Installation.md)
* Clone the [current repo](https://github.com/minecraftkids/minecraftOpenMod)
* Import the cloned repo as a Gradle project

### Create and install your own command

#### Java Quick Start
Study the existing sample commands. Each command is implemented by a class in com.logiccity.minecraft.api.command package. It must implement either [CommandInterface](http://minecraftkids.github.io/minecraftOpenMod/com/logiccity/minecraft/api/CommandInterface.html) or [ModCommandInterface](http://minecraftkids.github.io/minecraftOpenMod/com/logiccity/minecraft/api/ModCommandInterface.html). The main interfaces to Minecraft code are [GameInfo](http://minecraftkids.github.io/minecraftOpenMod/com/logiccity/minecraft/api/GameInfo.html) and [GameControl](http://minecraftkids.github.io/minecraftOpenMod/com/logiccity/minecraft/api/GameControl.html)

After implementing your own command, please see [Java tutorial](wiki/Java-Tutorial) to load it into the game. 
