## Crafting Table
### Shapeless
Shapeless recipes are added using `CraftingManager.registerShapelessRecipe(output, inputs...)`. The output can be an Item, Block, or an ItemStack. Each of the inputs can also be an Item, Block, ItemStack, or **an OreDictionary name**. There must be at least 1 input, but not more than 9.
#### Example
```js
CraftingManger.registerShapelessRecipe(Items.get("apple"), Items.get("wheat_seeds"), Items.get("carrot");
```
![Shapeless 1](http://puu.sh/jKJeg.png)
![Shapeless 2](http://puu.sh/jKJfT.png)

### Shaped
Shaped recipes are added using `CraftingManager.registerShapedRecipe`. This method takes 10 parameters. The first one is the output, and the latter 9 are the inputs. The output must be an Item, Block, or ItemStack. The inputs can be an Item, Block, ItemStack, or **an OreDictionary name**.
#### Example
```js
var carrot = Items.get("carrot");
var seed = Items.get("wheat_seeds");

CraftingManager.registerShapedRecipe(Items.get("apple"),
carrot, seed, carrot,
seed, null, seed,
carrot, seed, carrot);
```
![Shaped](http://puu.sh/jKK6w.png)

### Removal
`CraftingManager.removeAllRecipes` is used to remove all recipes (shaped and shapeless) for a given item/block/stack.

#### Examples
```js
CraftingManager.removeAllCraftingRecipes(Items.get("flint_and_steel"));
```
![Removing the Flint and Steel Recipe](http://puu.sh/jKL76.png)
```js
CraftingManager.removeAllCraftingRecipes(Items.get("iron_pickaxe"));
```
![Removing the Iron Pickaxe Recipe](http://puu.sh/jKL4H.png)


## Furnace
Furnace recipes can be added using `CraftingManager.registerFurnaceRecipe`. There are two variations of this method, the first one take the input and the output, and the second one takes the input, the output, and XP to be given to the player. The order of the parameters is `input, ouput(, xp)`. The `xp` is optional. **Note:** The experience is a float, if you want to return 1 xp, you must specify `1.0` for the `xp` parameter.
#### Example
```js
CraftingManager.registerFurnaceRecipe(Blocks.get("gravel"), Blocks.get("stone"));
```
![Add Gravel to Stone Furnace Recipe](http://puu.sh/jKLuo.png)
### Removal
```js
CraftingManager.removeAllFurnaceRecipes(Items.get("iron_ingot"));
```
![Remove Iron Ore to Iron Ingot Furnace Recipe](http://puu.sh/jKLRL.png)