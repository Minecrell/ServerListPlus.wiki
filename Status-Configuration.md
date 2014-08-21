The server status ping allows you to customize nearly all aspects of your server status ping. If you are looking for something complete, with most features used you can take a look at the [Features page](Features) with a complete example.

# Structure
The status configuration is divided in 2 sections:
- `Default` - This section is the default section that is used if the other section isn't used.
- `Personalized` - This section is used if the player had already joined the server once and therefore you can use his name (`%player%`) to personalize your server status ping.

Additionally you can define custom [Virtual Host configurations](Virtual-Hosts) for usage together with Forced Hosts, for example. Refer to the page for more information.

# Configuration
In each of the sections above you can customize your status features. We stay close to the protocol specification to allow the maximum of customization so the structure of this configuration _may_ change in the future. Here is the structure, click on a part to get more information about it):
- [`Description`](#descriptions) - previously also called MotD, main text in the server status ping.
- `Players` - multiple options regarding the player slots:
  - [`Max`](#player-count) - modify the maximum player count.
  - [`Hidden`](Player-Slots#examples) - hide your player slots completely.
  - [`Hover`](#player-hover-messages) - display a message when a player hovers the player count.
  - [`Slots`](Player-Slots) - custom player slot format - colorize, add something before it - a lot of things are possible.
- [`Version`](#outdated-version) - change the displayed version if an outdated client pings your server.
- [`Favicon`](Favicons) - use multiple server icons or display the player's head!

# Descriptions
TODO

# Player Hover Messages
TODO

# Player Count
TODO

# Outdated Version
TODO