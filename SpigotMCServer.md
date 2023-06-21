[ServerListPlus](https://www.spigotmc.org/resources/serverlistplus.241/) provides a simple but powerful configuration to customize the appearance of the server in the client's server list. It can change almost all parts of the status ping and even allows you to customize it per player. **ServerListPlusServer is a standalone implementation of ServerListPlus and can be run independently from any server implementation.**

![](https://user-images.githubusercontent.com/3035868/247523037-a87085f2-e37b-40af-a16a-b911c3cf0cba.png)

**IMPORTANT NOTE:** ServerListPlus is no longer receiving new features and is only updated to fix bugs or compatibility issues.

## Use cases
ServerListPlusServer runs independently from any server implementation as its own server, and can be launched just like a Minecraft server by running the JAR file. Because of that, it can be used as a lightweight and fast server that only provides the status ping for the server list.

- You can use it while your server is in construction and you want remind everyone trying to join to stay patient.
- You can use it as a placeholder for your real server while your server in under maintenance.

## Features
[ServerListPlus](https://git.io/slp) provides options in the configuration for:

- [**Description/Motd**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#descriptions) with [RGB colors and gradients](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#rgb-colors)
- [**Favicons**](https://github.com/Minecrell/ServerListPlus/wiki/Favicons) (Server icons): Load from files, URLs, or use the player's head for example
- [**Maximum player count**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#player-count)
- [**Custom player slot format**](https://github.com/Minecrell/ServerListPlus/wiki/Player-Slots)
- [**Player Hover Message**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#player-hover-messages): Displayed when a player hovers the player count in the server list
- [**Virtual/Forced Hosts**](https://github.com/Minecrell/ServerListPlus/wiki/Virtual-Hosts): Use a custom configuration if players ping the server by using a special IP/hostname to connect with
- [**Various placeholders**](https://github.com/Minecrell/ServerListPlus/wiki/Placeholders)
- Multiple entries to choose a random one from the list
- Personalize the status ping by adding the player's name to the messages

The [features page in the wiki](https://github.com/Minecrell/ServerListPlus/wiki/Features) describes all features in detail.

# Installation
This is the standalone server of ServerListPlus that is independent from any server implementation. You can also install ServerListPlus [as plugin for Bukkit/Spigot/Paper/Folia, BungeeCord, Velocity, Sponge or CanaryMod](https://www.spigotmc.org/resources/serverlistplus.241/).

1.  Download the server-JAR and copy it to a folder.
2.  Start the JAR from the command line, e.g. `java -jar server.jar`
3.  The configuration file is located in the the current folder: `ServerListPlus.yml`. Please refer to [the configuration page](https://github.com/Minecrell/ServerListPlus/wiki/Configuration) for more information.
4.  Choose a port for the server in the configuration file inside the `!Server` section.
5.  After you have customized the configuration to your likings you can reload the configuration with the `reload` command. If you've changed the port you need to stop the server first (type `stop`) and start it again.

## Development Builds
You can download the latest experimental development builds on the [Jenkins Server](https://ci.codemc.org/job/Minecrell/job/ServerListPlus/). They may provide better support for recent Minecraft versions. **Make sure to download the `-Server.jar`.**

# Configuration
The configuration file is located in the current folder: `ServerListPlus.yml`. Please refer to [the configuration page](https://github.com/Minecrell/ServerListPlus/wiki/Configuration) for more information.

For specific options for the Server itself, refer to the [ServerListPlusServer Wiki article](https://github.com/Minecrell/ServerListPlus/wiki/Standalone-Server#Configuration).

# Commands
- `slp` - Display an information page about the plugin and list all available commands.
- `reload` or `/slp rl` - Reload the plugin configuration.
- `save` - Save the plugin configuration.
- `enable` - Enable the plugin and start modifying the status ping.
- `disable` - Disable the plugin and stop modifying the status ping.
- `clean <favicons/players/requests>` - Delete all entries from the specified cache.
- `stop` - Stop the server

# Source
The application is completely open source and released under the terms and conditions of the [GNU General Public License](http://www.gnu.org/licenses/gpl-3.0). You are free to redistribute and/or modify it to your likings, but please add a link to the [GitHub Page](http://git.io/slp) of the application and redistribute it under a compatible license.
