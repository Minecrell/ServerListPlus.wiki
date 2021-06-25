> **Contents:** [Introduction](#top) | [Problems](#problems) | [Configuration](#configuration) | [Examples](#examples)

As of [ServerListPlus v3.1](https://github.com/Minecrell/ServerListPlus/releases/tag/3.1), the plugin allows modifiying the format of the player slots in your server status ping. Here is an example:

![](https://cloud.githubusercontent.com/assets/3035868/3996172/3cc81590-2932-11e4-800b-eb9be0b87890.png)

## Problems

While configuring the custom player slot format is quite easy, using that feature has also some downsides. If you want to use this feature, please take some minutes and make sure you understand them!

- **Your server version will be changed!** The custom player slots are displayed at the place of the outdated server version. So it is basicly the same as pinging your server with an older client version. Some server lists may use it to display the Minecraft version of your server. _This will no longer work._
- **The Minecraft client will display the server as outdated.** This includes the red icon as seen in the example above. If they hover the icon it will display `Client out of date` or `Incompatible version!`. There is no way to fix that from the plugin - Mojang would need to fix that in the client.

## Configuration
> Requires [ServerListPlus v3.2.2](https://github.com/Minecrell/ServerListPlus/releases/tag/3.2.2) or newer. See the [page history](https://github.com/Minecrell/ServerListPlus/wiki/Custom-Slots/e39b6d6a0d86f4d90f313b1b0c76f6b1154afac8) for older versions of the plugin. (Updating is recommended.)

You can customize your player slot format in the `Players` section of your server status configuration. Add  `Slots` there with a list of player slots format you want to use. If you add multiple ones then one is randomly chosen.

To add the player count and maximum player count to your custom slot format you can use these placeholders (together with all of the others available in the configuration):

- `%online%` - The current number of players on the server.
- `%max%` - The maximum number of players allowed on the server.
- `%player%` - The player's name (only if he has already logged in to the server one time!).

## Examples
- **Colorize your player slots!**

  ![](https://cloud.githubusercontent.com/assets/3035868/3996172/3cc81590-2932-11e4-800b-eb9be0b87890.png)

  1. Add the slot formatting to your `Default` configuration section:
    
    ```yaml
      Players:
        Slots:
        - '&7» &6&l%online%&c&l/&6&l%max%'
    ```

  2. _Optional._ Add a greeting to the player in front of the player slots:  
    Add this to your `Personalized` configuration section:
    
    ```yaml
      Players:
        Slots:
        - '&aHey, %player%! &7» &6&l%online%&c&l/&6&l%max%'
    ```
- **Hide your player slots!** There are two different ways how you can do it:
  - _Safer but less customizable._ This one doesn't have the [problems](#problems) mentioned above. You should consider using it instead of the more customizable one. However, if you also want to use the player hover message you should use the other way instead as this is not possible using this one.
  
    ![](https://cloud.githubusercontent.com/assets/3035868/3996274/df4ea102-2933-11e4-882a-b0c736df3ed5.png)

    Just set `Hidden` to `yes` or `true` in your `Players` configuration section and you're already done:

    ```yaml
      Players:
        Hidden: yes
    ```

  - _More customizable._ This one is just an empty custom player slot format as described above.

    ![](https://cloud.githubusercontent.com/assets/3035868/3996279/f102f95c-2933-11e4-85b7-371491f8e6d8.png)

    ```yaml
      Players:
        Slots:
        - ''
    ```
