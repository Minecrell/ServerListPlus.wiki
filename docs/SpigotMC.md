[ServerListPlus](https://git.io/slp) provides a simple but powerful configuration to customize the appearance of the server in the client's server list. It can change almost all parts of the status ping and even allows you to customize it per player.

![](https://user-images.githubusercontent.com/3035868/247523037-a87085f2-e37b-40af-a16a-b911c3cf0cba.png)  

**IMPORTANT NOTE:** ServerListPlus is no longer receiving new features and is only updated to fix bugs or compatibility issues.

## Features
[ServerListPlus](https://git.io/slp) provides options in the configuration for:

- [**Description/Motd**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#descriptions) with [RGB colors and gradients](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#rgb-colors)
- [**Favicons**](https://github.com/Minecrell/ServerListPlus/wiki/Favicons) (Server icons): Load from files, URLs, or use the player's head for example
- [**Maximum player count**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#player-count)
- [**Custom player slot format**](https://github.com/Minecrell/ServerListPlus/wiki/Player-Slots)
- [**Player Hover Message**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#player-hover-messages): Displayed when a player hovers the player count in the server list
- [**Virtual/Forced Hosts**](https://github.com/Minecrell/ServerListPlus/wiki/Virtual-Hosts): Use a custom configuration if players ping the server by using a special IP/hostname to connect with
- [**Various placeholders**](https://github.com/Minecrell/ServerListPlus/wiki/Placeholders) and [PlaceholderAPI support](https://github.com/Minecrell/ServerListPlus/wiki/Placeholders#placeholderapi) (Bukkit only)
- Multiple entries to choose a random one from the list
- Personalize the status ping by adding the player's name to the messages

The [features page in the wiki](https://github.com/Minecrell/ServerListPlus/wiki/Features) describes all features in detail.

# Installation
[ServerListPlus](https://git.io/slp) currently supports:

- Bukkit/Spigot/Paper/Folia
- BungeeCord
- Velocity
- Sponge
- CanaryMod

ServerListPlus is also available as [standalone server](https://www.spigotmc.org/resources/serverlistplusserver.20301/) that can be used independent from other server implementations e.g. during maintenance.

**When using Spigot, the latest release of ProtocolLib is required for most features to work.  
When using Paper, all functionality is also available WITHOUT ProtocolLib.**  
You can download it from: https://www.spigotmc.org/resources/protocollib.1997/

1.  Download the plugin and copy it in your plugins folder.
2.  Restart your server to load the plugin.
3.  The configuration file is located in the plugin folder: `ServerListPlus.yml`. Please refer to [the configuration page](https://github.com/Minecrell/ServerListPlus/wiki/Configuration) for more information.
4.  After you have customized the configuration to your likings you can enable the plugin by executing the `/serverlistplus enable` command. The plugin will stay disabled until you execute this command.

## Development Builds
You can download the latest experimental development builds on the [Jenkins Server](https://ci.codemc.org/job/Minecrell/job/ServerListPlus/). They may provide better support for recent Minecraft versions. 

# Configuration
The configuration file is located in the plugin folder: `ServerListPlus.yml`. Please refer to [the configuration page](https://github.com/Minecrell/ServerListPlus/wiki/Configuration) for more information.

# Commands & Permissions
- `/slp` - Display an information page about the plugin and list all available commands.
- `/slp reload` or `/slp rl` - Reload the plugin configuration.
- `/slp save` - Save the plugin configuration.
- `/slp enable` - Enable the plugin and start modifying the status ping.
- `/slp disable` - Disable the plugin and stop modifying the status ping.
- `/slp clean <favicons/players/requests>` - Delete all entries from the specified cache.

If `/slp` is used by another plugin you can also use `/serverlistplus` instead. The permission for all commands is `serverlistplus.admin`.

# Source
The plugin is completely open source and released under the terms and conditions of the [GNU General Public License](http://www.gnu.org/licenses/gpl-3.0). You are free to redistribute and/or modify it to your likings, but please add a link to the [GitHub Page](http://git.io/slp) of the plugin and redistribute it under a compatible license.
