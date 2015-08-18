## Loading Other Scripts
If you have a very large script it may be useful, for the purposes of code cleanliness and ease-of-maintenance. First, you'll want to split your code into a couple of files. For this example, the file will be `main.js` and `furnace.js`. After moving any code pertaining to furnaces to `furance.js`, we can add a line of code to `main.js` that tells ShadowJS to load `furnace.js`.
```
ShadowJS.eval("furnace.js");
```
This tells ShadowJS to parse and run the file called `furnace.js`. The path is automatically prefixed with `config/shadowdfacts/scripts/`, so there's no need to add that.

## Directly Accessing Java Classes
ShadowJS is built on top of [Nashorn] which allows us to do advanced things from our scripts, like directly accessing Java. To access a Java class, we call `Java.type`.
```
var System = Java.type("java.lang.System");

System.out.println("Hello from JavaScript!");
```
If you were to execute this script, `Hello from JavaScript!` would appear in the log as if you had added it to a mod in Java. Using [Nashorn] you can do pretty much anything that you'd do in Java, in JavaScript. **This feature should only be used by people familar with mod development and the Minecraft codebase.** I am not going to provide any documentation for this, if you know what you're doing, you can use this feature. **If you don't know what you're doing, you should not use this feature.**

[Nashorn]: http://www.oracle.com/technetwork/articles/java/jf14-nashorn-2126515.html