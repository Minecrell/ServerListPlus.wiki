> **Contents:**  [Introduction](#top) | [Favicon Sources](#favicon-sources) | [Configuration](#configuration) | [Player Heads](#player-heads) | [Additional Examples](#additional-examples)

As of [ServerListPlus v3.2](https://github.com/Minecrell/ServerListPlus/releases/tag/3.2), you can add multiple (randomly chosen) favicons to you server status. The plugin can load them from different sources, for example files, folders or URLs. Here is an example:

![](https://cloud.githubusercontent.com/assets/3035868/3996139/b563e444-2931-11e4-8096-3d1571814342.png)

As you can see, Notch's head is displayed there. You can use the player's head as your favicon - refer to [Player Heads](#player-heads) for more information about this feature.

## Favicon Sources
ServerListPlus can load the plugin from a lot of different sources.

- `Files` - Load from a specified file name or file path. Supported formats: `.png` (recommended), `.jpg`, `.bmp`, `.gif` (not animated)
- `Folders` - Search for favicon images in the specified folder. 
- `URLs` - Load from the Internet using a specified URL.
- `Heads` - Load favicon using a skin name. See [Player Heads](#player-heads) for more information. <sup>[v3.2.2+](https://github.com/Minecrell/ServerListPlus/releases/tag/3.2.2)</sup>
- `Helms` - Works like `Heads` but adds the helm to the favicon additionally. <sup>[v3.2.2+](https://github.com/Minecrell/ServerListPlus/releases/tag/3.2.2)</sup>
- `Encoded` - _Advanced use only._ Embed favicons directly into your configuration as [Base64](http://de.wikipedia.org/wiki/Base64) encoded image string.

## Configuration
The configuration of the favicons is done in the `Favicon` section of the server status configuration. You can add a new list with entries for all of the supported sources above. If you add multiple sources one will be randomly chosen. Please refer to [the examples](#additional-examples) for some examples.

There are also additional settings in the plugin configuration: <sup>[v3.2.2+](https://github.com/Minecrell/ServerListPlus/releases/tag/3.2.2)</sup>
- `RecursiveFolderSearch` - Also searches for favicons in sub folders when using the `Folders` source.
- `SkinSource` - The URL where the plugin gets the Minecraft Skins. Mojang's URL by default.
- `ResizeStrategy` - The plugin will resize too small or too big favicons by default (`SCALE`). If you don't want that set it to `NONE`.

## Player Heads
> Requires [ServerListPlus v3.2.2](https://github.com/Minecrell/ServerListPlus/releases/tag/3.2.2) or newer. See the [page history](https://github.com/Minecrell/ServerListPlus/wiki/Favicons/c83662f96dff52d2884fb390cc8b9ac0184ea449) for older versions of the plugin. (Updating is recommended.)

Do you want to use the head of the player as favicon? That's easy! You can do this directly without any additional third-party services!

1. **Display the default head (Steve) as default favicon** (for unknown players) - skip this step if you want to use your server icon instead.  
  Add this to your `Default` configuration section:

  ```yaml
    Favicon:
      Heads:
      # char is the name of the default skin
      - char
  ```

2. **Display the player's head as favicon!**  
  Add this to your `Personalized` configuration section:

  ```yaml
    Favicon:
      # Use the head of the player's skin
      Heads:
      - '%player%'
  ```

> **Note:** If you want to add the helm of the skin to the favicon you can use `Helms` instead of `Heads`.

## Additional Examples
Here are some additional examples of the favicon configuration so you can understand it better:

### Use 2 randomly chosen favicons from `favicon1.png` and `favicon2.png` in the plugin folder.

  ```yaml
    Favicon:
      # The file names here should be relative to the plugin folder.
      Files:
      - favicon1.png
      - favicon2.png
  ```

### Load all favicon files from the `icons` folder of the plugin.

  ```yaml
    Favicon:
      # The file names here should be relative to the plugin folder.
      Folders:
      - icons
  ```

### Display a perspective head of the player using [Visage](https://visage.surgeplay.com/).
  
  > **Note:** This service is not provided by us, but it is [open source](https://github.com/unascribed/Visage). We have no control over the returned images.  
**Use it at your own risk.**

  ![](https://i.imgur.com/FI320jl.png)

  1. **Display the default perspective head (Steve) as default favicon** (for unknown players) - skip this step if you want to use your server icon instead.  
    Add this to your `Default` configuration section:

    ```yaml
      Favicon:
        URLs:
        # Visage uses X-Steve to indicate the default skin
        - https://visage.surgeplay.com/head/64/X-Steve
    ```

  2. **Display the player's perspective head as favicon!**  
    Add this to your `Personalized` configuration section:

    ```yaml
      Favicon:
        URLs:
        - https://visage.surgeplay.com/head/64/%_uuid_%
    ```

  > **Note:** You *must* use https, and not http. The helm will always be included in the response. At this time, there is no way to disable it. You can also display a bust of the player, by using */bust/64/* instead of */head/64/*, like below:

![](https://i.imgur.com/Kk7tq6R.png)

### Display an isometric head of the player using [Cravatar.eu](http://cravatar.eu/).
  
  > **Note:** This service is not provided by us and is **not open source**. We have no control over the returned images.  
**Use it at your own risk.**

  ![](https://cloud.githubusercontent.com/assets/3035868/3996141/b9e11636-2931-11e4-9060-1aef52388dab.png)

  1. **Display the default isometric head (Steve) as default favicon** (for unknown players) - skip this step if you want to use your server icon instead.  
    Add this to your `Default` configuration section:

    ```yaml
      Favicon:
        URLs:
        # char is the name of the default skin
        - http://cravatar.eu/head/char/64.png
    ```

  2. **Display the player's isometric head as favicon!**  
    Add this to your `Personalized` configuration section:

    ```yaml
      Favicon:
        URLs:
        - http://cravatar.eu/head/%player%/64.png
    ```

  > **Note:** If you want to add the helm of the skin to the perspective head you can use `helmhead` in the URL instead of `head`.
