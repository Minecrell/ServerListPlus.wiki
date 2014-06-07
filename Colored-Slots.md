# Colored Slots

As of ServerListPlus v3.1, the plugin allows colorizing the player slots in your server status ping. An example can be found below, including personalization:

![Colored slots example](http://i.imgur.com/WUrmJpo.png)

While configuring ServerListPlus to colorize your slots is quite easy, using that feature has also some really major downsides:
- **Your server status version will be changed:** The colored slots are using the transmitted version name that is normally only displayed if you use an outdated client. To get them displayed on all clients, the protocol version is also changed so the client thinks the server is using a newer version. This does not affect anything ingame, but the client will display `Client out of date` when hovering the ping icon in the server list.
  - **Please note that this does also affect server lists!** Some server lists are using the status ping to display the correct Minecraft version the server is running. Using this feature will probably display your player count instead of the real Minecraft version.

## Configuration