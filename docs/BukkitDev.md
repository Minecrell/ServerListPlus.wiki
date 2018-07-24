[ServerListPlus](https://git.io/slp) provides a simple but powerful configuration to customize the appearance of the server in the client's server list. It can change almost all parts of the status ping and even allows you to customize it per player.

![](https://cloud.githubusercontent.com/assets/3035868/3996671/d00522a8-2937-11e4-9ced-6858df683990.png)

**Note:** If you're using ServerListPlus on Spigot and you're not using 1.8.3 or newer you need to use special versions of ServerListPlus:

- Spigot 1.8: [ServerListPlus v3.4.7-1.8](https://github.com/Minecrell/ServerListPlus/releases/download/3.4.7/ServerListPlus-3.4.7-Bukkit-1.8.jar)
- Bukkit/Spigot 1.7.x or Spigot 1.8 protocol hack: [ServerListPlus v3.4.7-1.7.X](https://github.com/Minecrell/ServerListPlus/releases/download/3.4.7/ServerListPlus-3.4.7-Bukkit-1.7.X.jar)

## Features
[ServerListPlus](https://git.io/slp) provides options in the configuration for:

- [**Description/Motd**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#descriptions)
- [**Favicons**](https://github.com/Minecrell/ServerListPlus/wiki/Favicons) (Server icons): Load from files, URLs, or use the player's head for example
- [**Maximum player count**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#player-count)
- [**Custom player slot format**](https://github.com/Minecrell/ServerListPlus/wiki/Player-Slots)
- [**Player Hover Message**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#player-hover-messages): Displayed when a player hovers the player count in the server list
- [**Virtual/Forced Hosts**](https://github.com/Minecrell/ServerListPlus/wiki/Virtual-Hosts): Use a custom configuration if players ping the server by using a special IP/hostname to connect with
- Multiple entries to choose a random one from the list
- Personalize the status ping by adding the player's name to the messages

The [features page in the wiki](https://github.com/Minecrell/ServerListPlus/wiki/Features) describes all features in detail.

# Installation
[ServerListPlus](https://git.io/slp) is currently supported on [Bukkit](http://dev.bukkit.org/bukkit-plugins/serverlistplus/), [Spigot](https://www.spigotmc.org/resources/serverlistplus.241/), [Paper](https://aquifermc.org/resources/serverlistplus.10/), [BungeeCord](https://www.spigotmc.org/resources/serverlistplus.241/), [Waterfall](https://aquifermc.org/resources/serverlistplus.10/), Canary, [Sponge](https://forums.spongepowered.org/t/serverlistplus/7520?u=minecrell) and as [Standalone Server](https://www.spigotmc.org/resources/serverlistplusserver.20301/).

**The latest release of ProtocolLib is required for most features to work on Bukkit/Spigot/Paper servers.** You can download it from: https://www.spigotmc.org/resources/protocollib.1997/

1.  Download the plugin and copy it in your plugins folder.
2.  Restart your server to load the plugin.
3.  The configuration file is located in the plugin folder: `ServerListPlus.yml`. Please refer to [the configuration page](https://github.com/Minecrell/ServerListPlus/wiki/Configuration) for more information.
4.  After you have customized the configuration to your likings you can enable the plugin by executing the `/serverlistplus enable` command. The plugin will stay disabled until you execute this command.

## Development Builds
> Development builds of this project can be acquired at the provided continuous integration server. 
  These builds have not been approved by the BukkitDev staff. Use them at your own risk.

You can download unsupported development builds on the [Jenkins Server](https://ci.codemc.org/job/Minecrell/job/ServerListPlus/). Use them at your own risk.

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
