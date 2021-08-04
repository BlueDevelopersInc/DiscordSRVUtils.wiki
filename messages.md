# Messages System!

DiscordSRVUtils Uses a Smart Messages System. 

## How to set any Discord Message in the Plugin

Any Message in the configurations that is a discord message uses the same way to customize it. If you want a normal Message, write the string normally, but if you want an embed, add the embed to messages folder. then set the message to "embed:name" do not put json extension.

## Placeholders

Depends on the message, for example afk message have "player" and you can use anything after it like "[player.name]". Must be a get method in the Player class, this is an example, other messages like welcome message have "user", "member" and "guild". Any of these must have [] and a .something (as i said needs to have a get method in the class)

[Join Support if you don't understand this](https://discordsrvutils.ml/support)