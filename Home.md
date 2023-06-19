[ServerListPlus](http://git.io/slp) provides an easy-to-use configuration for almost everything possible using the server status ping. The plugin aims to become the universal solution for server status ping customization, available for:
- Bukkit/Spigot/Paper/Folia
- CanaryMod
- Sponge
- BungeeCord
- Velocity

**Note:** Unfortunately the wiki is no longer publicly editable because of abuse. Please create an issue if you would like to suggest a change!

# Features
All features of the plugin are explained on the dedicated [Features page](Features), listed together with an explanation how to configure them. This page explains the installation of the plugin on your server.

# Download
You can download the plugin from these official download sites:
- [GitHub Releases](http://git.io/slp-releases) (recommended)
- [SpigotMC](http://www.spigotmc.org/resources/serverlistplus.241/)
- [Sponge](https://ore.spongepowered.org/Minecrell/ServerListPlus)
- [Development Builds](https://ci.codemc.org/job/Minecrell/job/ServerListPlus/) (experimental but usually stable, use this to get the latest updates)
- ~~[BukkitDev](http://dev.bukkit.org/bukkit-plugins/serverlistplus/)~~ (**OUTDATED**)

# Installation
1.  Make sure you are either running a Bukkit, Spigot, Paper, BungeeCord, Waterfall or Sponge server. Other server implementations are currently not supported. (You can request a port to another implementation in the [issue tracker](http://git.io/slp-issues) of the project.)
2.  Download the plugin from one of [the locations listed above](#download) and copy it to your plugin (mods for Sponge) folder.
3.  Restart your server to load the plugin.
4.  The configuration file is located in the plugin (Sponge: config/serverlistplus) folder: `ServerListPlus.yml` . Please refer to [the configuration page](Configuration) for more information.
5.  After you have customized the configuration to your likings you can enable the plugin by executing the `/serverlistplus enable` command. The plugin will stay disabled until you execute this command.

# Commands & Permissions
- `/slp` - Display an information page about the plugin and list all available commands.
- `/slp reload` or `/slp rl` - Reload the plugin configuration.
- `/slp save` - Save the plugin configuration.
- `/slp enable` - Enable the plugin and start modifying the status ping.
- `/slp disable` - Disable the plugin and stop modifying the status ping.
- `/slp clean <favicons/players/requests>` - Delete all entries from the specified cache.

If `/slp` is used by another plugin you can also use `/serverlistplus` instead. The permission to use the commands without making any changes (e.g. show version) is `serverlistplus.command`. `serverlistplus.admin` is required to make changes (e.g. reload configuration).

# Source
The plugin is completely open source and released under the terms and conditions of the [GNU General Public License](http://www.gnu.org/licenses/gpl-3.0). You are free to redistribute and/or modify it to your likings, but please add a link to the [GitHub Page](http://git.io/slp) of the plugin and redistribute it under a compatible license.
