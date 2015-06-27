[ServerListPlus](https://git.io/slp) provides a simple but powerful configuration to customize the appearance of the server in the client's server list. It can change almost all parts of the status ping and even allows you to customize it per player.

![](https://i.imgur.com/tOk5xZ2.png)

## Features
[ServerListPlus](https://git.io/slp) provides options in the configuration for:

- [**Description/Motd**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#descriptions)
- [**Favicons**](https://github.com/Minecrell/ServerListPlus/wiki/Favicons) (Server icons): Load from files, URLs, oruse the player's head for example
- [**Maximum player count**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#player-count)
- [**Custom player slot format**](https://github.com/Minecrell/ServerListPlus/wiki/Player-Slots)
- [**Player Hover Message**](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#player-hover-messages): Displayed when a player hovers the player count in the server list
- [**Virtual/Forced Hosts**](https://github.com/Minecrell/ServerListPlus/wiki/Virtual-Hosts): Use a custom configuration if players ping the server by using a special IP/hostname to connect with
- Multiple entries to choose a random one from the list
- Personalize the status ping by adding the player's name to the messages

The [features page in the wiki](https://github.com/Minecrell/ServerListPlus/wiki/Features) describes all features in detail.

### Implementation state
[ServerListPlus](https://git.io/slp) supports all features on Bukkit/Spigot and BungeeCord currently and has experimental support for Canary and Sponge. The configuration is identical on all implementations. The Sponge implementation supports everything except these features currently:

- [Custom player slot format](https://github.com/Minecrell/ServerListPlus/wiki/Player-Slots)
- [Custom outdated version string](https://github.com/Minecrell/ServerListPlus/wiki/Status-Configuration#outdated-version)

The plugin is still using the original **YAML configuration** simply because I don't have enough time to think about a new config right now and I would need to update the whole wiki. The core of the plugin (shared on all platforms) was never designed to allow a different config format so I would need to rewrite quite a lot. I _may_ do this at a later point when I have more time available.

## Installation
[ServerListPlus](https://git.io/slp) is currently supported on [Bukkit/Spigot](https://www.spigotmc.org/resources/serverlistplus.241/), [BungeeCord](https://www.spigotmc.org/resources/serverlistplus.241/), [CanaryMod](https://git.io/slp) and [Sponge](https://forums.spongepowered.org/t/serverlistplus/7520?u=minecrell) (experimental).

 1. Download the plugin and copy it to the mods folder.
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
[Development builds are available on my Jenkins Server.](http://ci.minecrell.net/job/ServerListPlus/) Make sure to download the Sponge build, the universal JAR **does not** support Sponge currently.

The source is available licensed under the [GNU General Public License](http://www.gnu.org/licenses/gpl-3.0) on [GitHub](https://git.io/slp).

