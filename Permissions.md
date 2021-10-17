All permissions except `hexnicks.nick.other`, `hexnicks.nonick.other`, `hexnicks.chat.advanced`, and `hexnicks.reload` are given to all players by default but can be negated by a permissions manager like [LuckPerms](https://luckperms.net/). Learn how to do that [here](#how-to-negate-permissions-with-LuckPerms).

A lot of these permissions are tied to commands, read command documentation [here](https://github.com/Majekdor/HexNicks/wiki/Commands).

## hexnicks.nick

This permission node allows players to use the command [/nick](https://github.com/Majekdor/HexNicks/wiki/Commands#nick) to change their nickname.

## hexnicks.nick.color

This permission node allows players to use standard color codes (ex. \<red\>, \<dark_blue\>) in their nicknames.

> Read about color formatting here.

## How to negate permissions with LuckPerms

If you wanted to, for example, only give certain groups permission to use gradients, you would need to negate the permission for the other groups. To do this using LuckPerms, you would run 
```
/lp group <group> permission set hexnicks.nick.gradient false
```
replacing `<group>` with the name of the group you're modifying.

<!--
- `hexnicks.nick` - Permission to change your own nickname.
- `hexnicks.nick.color` - Permission to use standard color codes in nicknames.
- `hexnicks.nick.hex` - Permission to use hex color codes in nicknames.
- `hexnicks.nick.gradient` - Permission to use gradients in nicknames.
- `hexnicks.nick.other` - Permissions to change other player's nicknames.
- `hexnicks.nonick` - Permission to remove your own nickname.
- `hexnicks.nonick.other` - Permission to remove other player's nicknames.
- `hexnicks.nickcolor` - Permission to use the nickcolor command to change only the nickname's color.
- `hexnicks.realname` - Permission to use the realname command.
- `hexnicks.reload` - Permission to reload the plugin.
- `hexnicks.chat.advanced` - Permission to inject things like click events into chat messages via MiniMessage.
-->