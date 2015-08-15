ShadowJS adds a command to Minecraft, `/hand`. This command prints the name of currently held item/block to the in-game chat in the form of COUNTxUNLOCALIZED_NAME@METADATA.

For example, if you had 1 Diamond in your hand and executed `/hand` the output would be `1xitem.diamond@0`
because there is 1 item, with the unlocalized name of `item.diamond` in your hand and it has the metadata value `0`.

If you were holding 1 White Wool and ran `/hand`, the output would be `1xtile.cloth@0` because there's 1 `tile.cloth` in your hand and it has metadata `0`. If you were to repeat this with Orange Wool, the output would be `1xtile.cloth@1` because Orange Wool is the same block has White Wool just with a different metadata value, `1` instead of `0`.