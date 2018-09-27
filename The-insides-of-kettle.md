![](https://i.imgur.com/PJn696Y.png)

Kettle consists of Paper, Forge and The scripting engine. Paper and Forge are bound together, which allows kettle to run both forge mods and bukkit/spigot plugins. Both Paper and Forge expose their APIs to The scripting engine, so they can be used in Scripts and Packages.


![](https://i.imgur.com/9ErI6az.png)

Scripting engine runs on GraalVM, which uses TruffleRuby, allowing to execute ruby Scripts and Packages.
Here's some context on how scripts may be composed [[1]](https://hastebin.com/oteguvutov.rb),[[2]](https://hastebin.com/gadodewipa.coffeescript)

