[ServerListPlus](https://git.io/slp) provides a simple but powerful configuration to customize the appearance of the server in the client's server list. It can change almost all parts of the status ping and even allows you to customize it per player.

![](https://i.imgur.com/tOk5xZ2.png)

**Note**: You need to install the [StatusProtocol](https://github.com/Minecrell/statusprotocol/releases) plugin for the full set of features.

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

## Installation
[ServerListPlus](https://git.io/slp) is currently supported on [Bukkit](http://dev.bukkit.org/bukkit-plugins/serverlistplus/), [Spigot](https://www.spigotmc.org/resources/serverlistplus.241/), [Paper](https://aquifermc.org/resources/serverlistplus.10/), [BungeeCord](https://www.spigotmc.org/resources/serverlistplus.241/), [Waterfall](https://aquifermc.org/resources/serverlistplus.10/), Canary, [Sponge](https://forums.spongepowered.org/t/serverlistplus/7520?u=minecrell) and as [Standalone Server](https://www.spigotmc.org/resources/serverlistplusserver.20301/).

 1. Download the plugin and copy it to the mods folder.
 2. For [Custom Player Slots](https://github.com/Minecrell/ServerListPlus/wiki/Player-Slots) support you need to install [StatusProtocol](https://github.com/Minecrell/statusprotocol) from [GitHub Releases](https://github.com/Minecrell/statusprotocol/releases).
 2. Restart the server.
 3. The configuration is located in the `config/serverlistplus` folder and is called `ServerListPlus.yml`. [The wiki page](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration) explains the main part of the configuration quite well.
 4. By default the plugin will do nothing until it is enabled using `/slp enable`. This is because I don't want it to touch anything until it is fully configured.

## Commands & Permissions
- `/slp` - Display an information page about the plugin and list all available commands.
- `/slp reload` or `/slp rl` - Reload the plugin configuration.
- `/slp save` - Save the plugin configuration.
- `/slp enable` - Enable the plugin and start modifying the status ping.
- `/slp disable` - Disable the plugin and stop modifying the status ping.
- `/slp clean <favicons/players/requests>` - Delete all entries from the specified cache.

The permission for all commands is `serverlistplus.admin`.

## Download
Download [ServerListPlus v3.4.7](https://github.com/Minecrell/ServerListPlus/releases/download/3.4.7/ServerListPlus-3.4.7-Universal.jar) (stable) from [GitHub Releases](https://github.com/Minecrell/ServerListPlus/releases).

### Development Builds
You can download unsupported development builds from the [Jenkins Server](https://ci.codemc.org/job/Minecrell/job/ServerListPlus/). Use them at your own risk.

### Source
The source is available licensed under the [GNU General Public License](http://www.gnu.org/licenses/gpl-3.0) on [GitHub](https://git.io/slp).