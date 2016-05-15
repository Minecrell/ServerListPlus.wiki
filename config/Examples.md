Here is the configuration for the full example on the [Features page](Features):

![](https://cloud.githubusercontent.com/assets/3035868/3996671/d00522a8-2937-11e4-9ced-6858df683990.png)
![](https://cloud.githubusercontent.com/assets/3035868/3997072/e79d8ea6-293b-11e4-9bda-916ea693df4b.png)

# Configuration
```yaml
--- !Status
Default:
  Description:
  - |-
    &a» A Minecraft Network.
    &7[&a&lPvP&7], [&a&lMinigames&7], and much more!
  Players:
    Max:
    - 1000
    Slots:
    - '&7» &7&l%online%&7/&7&l%max%'
    Hover:
    - |-
      &aWelcome to &lA Minecraft Network&a!
      
        - &aHub: &e%online@hub%/250 players online
        - &aMinigames: &e%online@games%/500 players online
        - &aPvP: &e%online@pvp%/250 players online
      
      &aJoin now and play together with %random_player% ...
  Favicon:
    Heads:
    - char
Personalized:
  Description:
  - |-
    &a» A Minecraft Network. &7|  &eHello, &l%player%!
    &7[&a&lPvP&7], [&a&lMinigames&7], and much more!
  Favicon:
    Heads:
    - '%player%'
Banned:
  Description:
  - |-
    &aA Minecraft Network. &7|  &eHello, &l%player%!
    Seems you're banned! Goodbye
  - |-
    &aA Minecraft Network. &7|  &eHello, &l%player%!
    Nope. Just nope
```