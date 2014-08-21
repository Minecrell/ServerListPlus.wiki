[ServerListPlus](http://git.io/slp) is the most customizable server status ping plugin for Minecraft. It provides an easy-to-use configuration for almost everything possible using the server status ping. The plugin aims to become the universal solution for server status ping customization, available for Bukkit/Spigot and for BungeeCord servers.

![](https://cloud.githubusercontent.com/assets/3035868/3996671/d00522a8-2937-11e4-9ced-6858df683990.png)

# Features
- Custom status descriptions (MotD)!
- Messages when a player hovers the player amount in the server list!
- Change the displayed version when an outdated or newer client pings your server!
- Change the displayed maximal player count in the status ping!
- Load favicons from URLs or display a random icon from the configuration!
- Multiple randomly chosen descriptions, favicons, maximal player counts, ...!
- Personalize your status ping by adding the player's name!
- Use the heads of your players as favicon!
- Use symbols or special characters directly by in your configuration without any escaping!
- Supports both CraftBukkit/Spigot and BungeeCord!

# Installation
1. Make sure you are either running an Bukkit/Spigot or BungeeCord servers. Other server implementations are currently not supported. (You can request a port to another implementation in the [issue tracker](http://git.io/slp-issues) of the project.)
2. Download the plugin from one of [the locations listed above](#download) and copy it in your plugin folder.
3. Restart your server to load the plugin.
4. The configuration file is located in the plugin folder: `ServerListPlus.yml`. Please refer to [the configuration page](Configuration) for more information.
5. After you have customized the configuration to your likings you can enable the plugin by executing the `/serverlistplus enable` command. The plugin will stay disabled until you execute this command.

## Development Builds
You can download unsupported development builds on the [Jenkins Server](http://ci.minecrell.net/job/ServerListPlus/). Use them at your own risk.

# Configuration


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
