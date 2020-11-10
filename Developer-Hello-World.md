<h3>Developer Hello World</h3>

<p>
After the successful installation, we can start with a simple Hello World example.
</p>

<b>Extend from our API</b>
```
public class Main extends CorePlugin {
```

<b>Implement the required methods</b>
```
@Override
public void onEnable() {
  super.onEnable();
}

@Override
public void registerCommand() {
}

@Override
public void registerListener() {
}

@Override
public void buildConfig() {
}

@Override
public void reload() {
}
```

<b>Configure onEnable()</b>
```
@Override
public void onEnable() {
  super.onEnable();

  # The material in the /core inventory list
  this.setDisplayItem(CompatibleMaterial.OAK_SIGN.getMaterial());
  # The help command in the /core inventory
  this.setHelpCommand("test");
  # The name of the plugin
  this.setPluginName("Test");
}
```

<b>Plugin.yml</b>
```
name: Test
main: org.example.test.Main
author: ludgart
version: 0.0.1
api-version: 1.13
website: https://minecraft.plugin.zocker.pro/
```

<b>Compile and Run<b>
<p>
Compile the plugin and move the compiled jar into your /plugins directory and start the server<br>
Join your server and typ the command <b>/core</b><br>
Now it should display your plugin. <br>
Your plugin is ready for more stuff!<br>
</p>
