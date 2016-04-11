### Install and start the modified Minecraft client
* Install the latest version of [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). This is required to load custom Java commands and optionally setup IDE
* Download 1.8.8.mod.zip on the [release page](../releases)
* Unzip to the Minecraft's versions directory. On Windows OS it is at: %appData%/.minecraft/versions
![](https://raw.githubusercontent.com/minecraftkids/minecraftOpenMod/master/doc/tutorial/mcInstall.JPG)
* Launch Minecraft and create a profile using version 1.8.8.mod. Make sure to point the Java Executable to the installed JDK javaw(.exe):
![](https://raw.githubusercontent.com/minecraftkids/minecraftOpenMod/master/doc/tutorial/mcModProfile.JPG)
* start the game with the profile:
![](https://raw.githubusercontent.com/minecraftkids/minecraftOpenMod/master/doc/tutorial/mcLaunchMod.JPG)

### Setup IDE
You can use any Java IDE for this project. There is no third party dependencies out side of JRE. 
If you are interested in using the popular [Eclipse](https://eclipse.org/)/[Gradle](http://gradle.org/) setup:
* [Install Gradle Plugin](https://github.com/eclipse/buildship/blob/master/docs/user/Installation.md)
* Clone the [current repo](https://github.com/minecraftkids/minecraftOpenMod)
* Import the cloned repo as a Gradle project

### Create and install your own command
