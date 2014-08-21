[ServerListPlus](http://git.io/slp) is the most customizable server status ping plugin for Minecraft. It provides an easy-to-use configuration for almost everything possible using the server status ping. The plugin aims to become the universal solution for server status ping customization, available for Bukkit/Spigot and for BungeeCord servers.

![](https://cloud.githubusercontent.com/assets/3035868/3996671/d00522a8-2937-11e4-9ced-6858df683990.png)

# Features
[ServerListPlus](http://git.io/slp) is the most customizable server status ping plugin for Minecraft. It allows you to customize:
- [**Descriptions**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#descriptions) (MotD)!
- [**Favicons**](https://github.com/Minecrell/ServerListPlus/wiki/Favicons) (Server icons): Load from files, URLs, or for example - use the player's head!
- [**Maximum player count!**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#player-count)
- [**Custom player slot format!**](https://github.com/Minecrell/ServerListPlus/wiki/Player-Slots)
- [**Player Hover Message**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#player-hover-messages): Display a message when a player hovers the player count in the server list!
- [**Virtual/Forced Hosts**](https://github.com/Minecrell/ServerListPlus/wiki/Virtual-Hosts): Customize your server status ping depending on the IP used to ping your server!
- Add multiple entries to choose a random one from your list!
- Personalize your status ping by adding the player's name to your messages!
- Use symbols or special characters directly by in your configuration without any escaping!

Please refer to the [features page in the wiki](https://github.com/Minecrell/ServerListPlus/wiki/Features) for even more available features.

# Installation
1.  Make sure you are either running an Bukkit/Spigot or BungeeCord servers. Other server implementations are currently not supported. (You can request a port to another implementation in the [issue tracker](http://git.io/slp-issues) of the project.)
2.  Download the plugin from one of [the locations listed above](#download) and copy it in your plugin folder.
3.  Restart your server to load the plugin.
4.  The configuration file is located in the plugin folder: `ServerListPlus.yml`. Please refer to [the configuration page](Configuration) for more information.
5.  After you have customized the configuration to your likings you can enable the plugin by executing the `/serverlistplus enable` command. The plugin will stay disabled until you execute this command.

## Development Builds
> Development builds of this project can be acquired at the provided continuous integration server. 
  These builds have not been approved by the BukkitDev staff. Use them at your own risk.

You can download unsupported development builds on the [Jenkins Server](http://ci.minecrell.net/job/ServerListPlus/). Use them at your own risk.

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

# Statistics
The plugin is collecting some information about your server only for **statistical purposes**. It uses the [MCStats / Plugin Metrics](http://mcstats.org/learn-more/) system to provide the collected information for everyone at the [ServerListPlus page on MCStats](http://mcstats.org/plugin/ServerListPlus). It is **not** possible to track a specific server from the collected data. This is enabled by default so if you do *not* want the plugin to collect information about your server, you can disable it in the plugin configuration section by setting `Stats` to `false`.

These are the statistical information collected from your server:

- The version of the Metrics implementation used by the plugin.
- Plugin and Server version.
- Auth mode (online mode / offline mode).
- Current player count.
- Additional data about your host system:
    - Operating system name, version and architecture.
    - Number of cores.
    - Java version.

# Source
The plugin is completely open source and released under the terms and conditions of the [GNU General Public License](http://www.gnu.org/licenses/gpl-3.0). You are free to redistribute and/or modify it to your likings, but please add a link to the [GitHub Page](http://git.io/slp) of the plugin and redistribute it under a compatible license.
