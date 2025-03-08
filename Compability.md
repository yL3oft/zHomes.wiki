# Requirements
zHomes doesn't depend on any other other plugins, however, it does **soft depend** of some plugins, like [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
It is compiled with Java 17, so supports every java above 17
# Supported server software & versions
| Software Type | Software Name                    | Software Version |
| ------------- | -------------------------------- | ---------------- |
| Vanilla       | [Bukkit](https://getbukkit.org), [Spigot](https://getbukkit.org/download/spigot), [Paper](https://papermc.io/downloads/paper), [Purpur](https://purpurmc.org/download/purpur), [PufferFish](https://pufferfish.host/downloads)  | ✔ (1.8 - 1.21) |
| Proxy         | [BungeeCord](https://ci.md-5.net/job/BungeeCord/), [Velocity](https://papermc.io/downloads/velocity)  | ❌ NOT SUPPORTED |
| The others    | [Sponge](https://spongepowered.org), [Fabric](https://fabricmc.net), [Forge](https://forums.minecraftforge.net), Thermos, [Magma](https://magmafoundation.org), [Mohist](https://mohistmc.com), CatServer  | NOT TESTED |
-----------------------------------------------------------------------------------------------------------------------------
# PlaceholderAPI
PlaceholderAPI is supported in zHomes, and have it own hook to it too!

You can find pretty much all you need to know about PlaceholderAPI in the [PlaceholderAPI Wiki](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki)

### Here is a list of all the placeholders zHomes add has a [hook](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/PlaceholderExpansion) to PlaceholderAPI
* Remember that the Output comes has String, for example, True and False will come "true" and "false" in String, not as a Boolean.

| Identifier | Description | Output |
| --- | --- | --- |
| %zhomes_hashome_<home>% | Check if the player contains the home in <home> | True or False |
| %zhomes_numberofhomes% | Count up all players homes | Number |
| %zhomes_homes% | Gets player's homes, in the same format as /homes | Text |
| %zhomes_limit% | Gets the player limit of homes | Number |