### Console commands in the mod

To help you to debugging/developing the mod or to add some tile entities there are some commands in the mod.

**/increasePollution <amount>** increases the pollution at the point where you are standing by the amount. If amount is negative pollution will be reduced.

**/getPollution** shows you an amount of the pollution at point where you are standing.

**/getRegTiles <path>** gets the list of all tile entities ids and writes it to the file(TilesNames.txt) in the selected path

**/testCCPM** gives you the "Test wand", which can be used to discover the tile entity id by clicking them.

# Commands to interact with the mod's configuration

**/addTile <pollutionAmount>** adds a tile entity under you to the configuration. pollutionAmount is amount of pollution, which machine will produce.

**/removeTile <id>** removes a tile from configuration.

**/saveEcologyModCfg** saves all changes, you made in the configuration. You can send changed config(PollutionConfig.json in config folder) to me, if you want.

