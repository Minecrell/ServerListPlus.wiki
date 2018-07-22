> You have more ideas? Feel free to request additional placeholders in our [issue tracker](http://git.io/slp-issues).

The plugin supports these placeholders:

- `%player%` - The player's name, as long he had already joined the server once.
- `%uuid%` - The player's UUID, e.g. `e63cec43-38f5-41d0-b7f3-8593ae0c862f`.
- `%_uuid_%` - The player's UUID, but without dashes, e.g. `e63cec4338f541d0b7f38593ae0c862f`.
- `%online%` - The count of online players currently on the server.
- `%max%` - The maximal player count possible on the server.
- `%random_player%` - A random player currently playing on the server.
- `%last_online_duration%`, `%last_online_precise_duration%`, `%last_online_date%`, `%last_online_datetime%` - The duration since the last time the player was online, or the date.
- `%ban_reason%` - The reason the player is banned (if banned).
- `%ban_operator%` - The operator that banned the player (if banned).
- `%ban_expiration_date%`, `%ban_expiration_datetime%` - When the ban of the player will expire

There are also placeholders that take an argument when they're used:

- `%online@server%`, `%online@world%` - The count of online players currently on a specific server or world. The first is for BungeeCord, the second one for Bukkit/Spigot. Replace `server` or `world` with the name.
- `%last_online_duration@locale%`, `%last_online_precise_duration@locale%`, `%last_online_date@locale%`, `%last_online_datetime@locale%`, `%ban_expiration_date@locale%`, `%ban_expiration_datetime@locale%` - Sets the locale of how the date is being rendered.
- `%last_online_date|format%`, `%last_online_datetime|format%`, `%ban_expiration_date|format%`, `%ban_expiration_datetime|format%` - Sets the format of how the date is being rendered. Normal POSIX formatting
- `%last_online_date|format@locale%`, `%last_online_datetime|format@locale%`, `%ban_expiration_date|format@locale%`, `%ban_expiration_datetime|format@locale%` - Set format and locale of the date being rendered. (First `|`, then `@`!)


## Random player list
You can add a list of random player names in a customizable format using this placeholder. The general synax is: `%random_players(@server)(,limit)(|separator)%`. This is probably quite confusing first, so let's explain this in detail:

- The parameters in the brackets are all optional.
- The server specifies the server or world the player names are taken from.
- The limit specifies how many players should be displayed at maximum.
- The separator is inserted between every of the player names.

### Examples
- A green player list, with max. 5 players each on his own line:

  ```
  &a%random_players,5|
  &a%
  ```
- A green player list with max. 3 players from the world `world`, on one line (separated with `,`):

  ```
  &a%random_players@world,3|, %
  ```