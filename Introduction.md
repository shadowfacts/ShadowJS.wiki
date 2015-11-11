ShadowJS uses the [JavaScript] (JS for short) scripting language. The very nature of JavaScript, in that it's a programming language, allows us to not only modify the game, but have built in logic, making ShadowJS a very powerful tool.

## Installing
ShadowJS can be installed exactly the same way you'd install any other mod. Just drop it in the `mods/` folder and you're good to go.

**Warning:**

ShadowJS uses the Nashorn engine which was first included in Java 1.8. **Java 1.8 is required for ShadowJS to function.**

## Getting Started
To use ShadowJS you'll need to create a file in `config/shadowfacts/scripts/` called `main.js`. When ShadowJS loads, it looks for this `main.js` file and runs it.

### Printing
The very first thing to do is print something to the console to make sure ShadowJS is loading our script. The `print(String msg)` function can be used to achieve this very easily. To `main.js` add a call to print a little message:
```js
print("Hello from JavaScript!");
```
Now, when you start up Minecraft, you'll see this message appear in the log.
**Note:** It might take a while for the message to show up, ShadowJS scripts get executed during the very last initialization phase.

### Variables
Variables can be used to store things to make code cleaner if you're using it a lot. Variables are defined using the `var` keyword in JavaScript.
```js
var cobblestone = Blocks.get("cobblestone");
```

## Internal Names
In ShadowJS scripts, blocks and items are not referred to by their in-game names (e.g. "Diamond Pickaxe"), they are instead referred to by their internal names, e.g. `diamond_pickaxe`. Internal names aren't language specific (although they're often in English) and don't have spaces or other special characters in them.

### Locating Internal Names
The easiest way to find the internal name of a block or item is to hold it in your hand and run the `/hand` command, provided by ShadowJS. `/hand` prints the mod id, internal name, and metadata value of the item being held in your hand in the format:
```js
modid:name:metadata
```
For example, if you were to run `/hand` while holding 1 iron ingot in your hand, the output would be:
```js
minecraft:iron_ingot:0
```
Most mods have separate names for every item and block, however some mods use 1 item name for every item in-game, e.g. [OpenComputers]. If you ran `/hand` while holding an OpenComputers Tier 1 CPU, the output would be:
```js
OpenComputers:item:29
```
The mod id of OpenComputers is `OpenComputers`, the name of the item is `item` because OpenComputers uses 1 item with different damage values for every item it adds, and the damage value is `29` because the way OC differentiates the items is by giving every item with the name `item` a different damage value. **These items are referred to has _multi-items_**.

## Items and Blocks
The core of ShadowJS lies with items and blocks. Items and blocks can be retrieved using the `Items.get` and `Blocks.get` respectively. There are a couple of variations of these methods, differentiated by the parameters they accept.

##### `Items.get(String modId, String id)` and `Blocks.get(String modId, String id)`
These methods are the base methods, they accept the mod id and internal name of the block or item. These can be found using the `/hand` command (see the Locating Internal Names section).

##### `Items.get(String id)` and `Blocks.get(String id)`
These methods are convenience methods used to make retrieving vanilla Minecraft items easier. They simple call the above method with the `modId` of `"minecraft"` and the item/block id that's passed in.

### Working with multi-items
Items and blocks don't contain metadata, which is important when working with multi-items. To use multi-items you must use ItemStacks. ItemStacks, depsite the name, contain either an item or a block, as well as its metadata. Retreiving ItemStacks is very similar to retrieving blocks and items. For example, to retrieve the OpenComputers Tier 1 CPU from the Locating Internal Names example, we would call two methods:
```js
var cpu = ItemStacks.get("OpenComputers", "item").setMetadata(29);
```
The variable `cpu` now contains the Tier 1 CPU from OpenComputers.


[JavaScript]: https://developer.mozilla.org/en-US/docs/Web/JavaScript
[OpenComputers]: http://oc.cil.li/