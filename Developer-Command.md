<h3>Developer Command</h3>
<p>
Every created command run async. <br>
That mean, the command run in background and not directly in the main thread. In future you can turn off these behavior.
</p>

<b>Package</b>
<p>
Create an new "command" package for all our commands.
</p>
<img src="https://i.gyazo.com/ba0968cb48fd686cd801e3ec66505dab.png">
<p>
Create in the package an new Java Class with your new command name. Example "TestCommand"
</p>

<b>Extend from our API</b>

```
public class TestCommand extends Command {
```

<b>Implement the methods</b>

```
@Override
public List<String> onTabComplete(CommandSender commandSender, String[] strings) {
  return null;
}

@Override
  public void onExecute(CommandSender commandSender, String[] strings) {
}
```

<b>Constructor</b>

```
public TestCommand() {
  super("test", "permission.test", new ArrayList<>());
}
```
<p>
With this constructur we call the super class from the extended "Command" class. <br>
In the first part you can set the executing command. In this example is it "test". <br>
In the second part you can set the required permission for the player.<br>
The last part are the aliases, but in this scenario we dont need aliases.<br>
</p>

<b>Constructor with aliases</b>

```
public TestCommand() {
  super("test", "permission.test", new String[]{"tests", "testo", "tester"});
}
```

<b>Method onExecute()</b>

```
@Override
public void onExecute(CommandSender sender, String[] args) {
# Check if only the player executed this command
if (!(sender instanceof Player)) return;
  if (args.length == 0) {
    Player player = (Player) sender;
    player.sendMessage(TextComponent.fromLegacyText("Test"));
    return;
  }
}
```

<b>Command registration</b>
<p>
To make that work, we need to register the command in our Main Java Class in the registerCommand() Method
</p>

```
@Override
public void registerCommand() {
  getCommand("test").setExecutor(new TestCommand());
}
```

<p>
One of the most common mistakes is, that we also need to run the registerCommand() Method from the onEnable() Method.<br>
Switch to the method and add following line
</p>

```
@Override
public void onEnable() {
  super.onEnable();

  this.setDisplayItem(CompatibleMaterial.OAK_SIGN.getMaterial());
  this.setHelpCommand("core");
  this.setPluginName("MZP-Core");
		
  this.registerCommand();
}

```

<b>Plugin.yml</b>
<p>
The last step is to add the command into our Plugin.yml file.
</p>

```
name: Test
main: org.example.test.Main
author: ludgart
version: 0.0.1
api-version: 1.13
website: https://minecraft.plugin.zocker.pro/

commands:
  test:
    aliases: [tests,testo,tester]
```

<b>Compile & Run</b>
<p>
Compile the plugin and put the compiled JAR file into your /plugins directory. After the restart you can your new command. Try it out!
</p>


