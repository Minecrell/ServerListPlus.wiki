As of ServerListPlus v3.1, the plugin allows colorizing the player slots in your server status ping. An example can be found below, including personalization:

![Colored slots example](http://i.imgur.com/WUrmJpo.png)

While configuring ServerListPlus to colorize your slots is quite easy, using that feature has also some really major downsides:
- **Your server status version will be changed:** The colored slots are using the transmitted version name that is normally only displayed if you use an outdated client. To get them displayed on all clients, the protocol version is also changed so the client thinks the server is using a newer version. This does not affect anything ingame, but the client will display `Client out of date` when hovering the ping icon in the server list.
  - **Please note that this does also affect server lists!** Some server lists are using the status ping to display the correct Minecraft version the server is running. Using this feature will probably display your colored player count instead of the real Minecraft version.

## Configuration
Adding colored slots using ServerListPlus is actually really easy! As already mentioned, they are using the version name that is only displayed when the client or server is outdated. The new version added support for changing it together with new player count placeholders - together they make the colored slots in the server list.

1. Add a new section to your server status ping configuration, on the same level as `Description` and `Players` called `Version`.
2. Inside this section you can modify the outdated version name by setting a list of slot formats to `Name`.
3. After that you still need to make up to date clients display the colored slots, for that you change the protocol version to a higher number (for example 999) by setting it to `Protocol`.

## Example
Here is an example configuration for the picture above:
```yaml
Default:
  Description:
  - |-
    &aA Minecraft Network
    &bWe have updated our server to Minecraft &l1.7&b!
  Version:
    # Colored slots formatting. You can use the placeholders '%online%' and '%max%'!
    Name:
    - '&c&l%online%&6/&c&l%max%'
    # We use a high protocol version here so the client will display the colored slots!
    Protocol: 999
Personalized:
  Version:
    # If we know the player's name we add it in front of the slots!
    Name:
    - '&eHey, %player%! &7» &c&l%online%&6/&c&l%max%'
```