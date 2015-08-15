ShadowJS uses the [JavaScript] (JS for short) scripting language. The very nature of JavaScript, in that it's a programming language, allows us to not only modify the game, but have built in logic, making ShadowJS a very powerful tool.

## Installing
ShadowJS can be installed exactly the same way you'd install any other mod. Just drop it in the `mods/` folder and you're good to go.

**Warning:**

ShadowJS uses the Nashorn engine which was first included in Java 1.8. **Java 1.8 is required for ShadowJS to function.**

## Getting Started
To use ShadowJS you'll need to create a file in `config/shadowfacts/scripts/` called `main.js`. When ShadowJS loads, it looks for this `main.js` file and runs it.

### Printing
The very first thing to do is print something to the console to make sure ShadowJS is loading our script. The `print(String msg)` function can be used to achieve this very easily. To `main.js` add a call to print a little message:
```
print("Hello from JavaScript!");
```
Now, when you start up Minecraft, you'll see this message appear in the log.
**Note:** It might take a while for the message to show up, ShadowJS scripts get executed during the very last initialization phase.

### Variables
Variables can be used to store things to make code cleaner if you're using it a lot. Variables are defined using the `var` keyword in JavaScript.
```
var cobblestone = Blocks.get("cobblestone");
```


[JavaScript]: https://developer.mozilla.org/en-US/docs/Web/JavaScript