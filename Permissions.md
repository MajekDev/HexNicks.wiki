All permissions except `hexnicks.nick.other`, `hexnicks.nonick.other`, `hexnicks.chat.advanced`, and `hexnicks.reload` are given to all players by default but can be negated by a permissions manager like [LuckPerms](https://luckperms.net/). Learn how to do that [here](#how-to-negate-permissions-with-LuckPerms).

A lot of these permissions are tied to commands, read command documentation [here](https://github.com/Majekdor/HexNicks/wiki/Commands).

## hexnicks.nick

This permission node allows players to use the command [/nick](https://github.com/Majekdor/HexNicks/wiki/Commands#nick) to change their nickname.

## hexnicks.nick.color

This permission node allows players to use standard color codes (ex. \<red\>, \<dark_blue\>) in their nicknames.

> Read about color formatting [here](https://github.com/MajekDev/HexNicks/wiki/Color-Formatting).

## hexnicks.nick.hex

This permission node allows players to use hex color codes (ex. \<#aabbcc\>, \<color:#aabbcc\>) in their nicknames.

## hexnicks.nick.gradients

This permission node allows players to use gradients in their nicknames.

> See gradient examples here.

## hexnicks.nick.other

This permission node is intended for staff and allows them to use the command [/nickother](https://github.com/Majekdor/HexNicks/wiki/Commands#nickother) to change the nickname of other players.

## hexnicks.nonick

This permission node allows players to use the command [/nonick](https://github.com/Majekdor/HexNicks/wiki/Commands#nonick) to remove their nickname.

## hexnicks.nonick.other

This permission node is intended for staff and allows them to remove the nickname of another player using [/nonick](https://github.com/Majekdor/HexNicks/wiki/Commands#nonick).

## hexnicks.nickcolor

This permission node allows players to use [/nickcolor](https://github.com/Majekdor/HexNicks/wiki/Commands#nickcolor) to change just the color of their nickname.

## hexnicks.realname

This permission node allows players to use [/realname](https://github.com/Majekdor/HexNicks/wiki/Commands#realname) to view the name of a player using a certain nickname.

## hexnicks.reload

This permission node is intended for staff and allows them to use [/nicksreload](https://github.com/Majekdor/HexNicks/wiki/Commands#nicksreload) to reload the plugin.

## hexnicks.chat.advanced

This permission node is a dangerous one to grant as it allows players to inject things like hover events and click-to-run-command events into chat. Players without this permission will only be able to use MiniMessage tags for colors in chat. This permission allows them to use all MiniMessage tags in chat.

> Read about chat formatting [here](https://github.com/MajekDev/HexNicks/wiki/Chat-Formatting).

## Blocking Certain Color Usage

You can block players, or ranks if you use a permissions manager, from using certain colors via permissions. Simply give them the permission `hexnicks.color.<name>.block` replacing `<name>` with the name of the color code you wish to block them from using. Use the standard Minecraft color names, they can be found [here](https://minecraft.fandom.com/wiki/Formatting_codes).

## How to negate permissions with LuckPerms

If you wanted to, for example, only give certain groups permission to use gradients, you would need to negate the permission for the other groups. To do this using LuckPerms, you would run 
```
/lp group <group> permission set hexnicks.nick.gradient false
```
replacing `<group>` with the name of the group you're modifying.