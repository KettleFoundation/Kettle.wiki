![](https://i.imgur.com/pptLkJI.png)

_The insides_

Kettle consists of Paper, Forge and The scripting engine. Paper and Forge are bound together, which allows kettle to run both forge mods and bukkit/spigot plugins. Both Paper and Forge expose their APIs to The scripting engine, so they can be used in Scripts and Packages.


![](https://i.imgur.com/dWOleXY.png)

_The scripting engine_

Scripting engine runs on GraalVM, which uses TruffleRuby, allowing to execute ruby Scripts and Packages.
