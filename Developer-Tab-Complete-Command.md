<h3>Developer Tab Complete Command</h3>
<p>
For easy handling, you can add our tab complete technology<br>
Go to your TestCommand file and in the bottom you will find a empty onTabComplete() Method.<br>
Add following code:
</p>

```
@Override
public void onExecute(CommandSender sender, String[] args) {
  List<String> completions = new ArrayList<>();

  if (args.length == 0) {
    SUB_COMMANDS.forEach(subCommand -> completions.add(subCommand.getName()));
  } else if (args.length == 1) {
    SUB_COMMANDS.stream().filter(subCommand -> subCommand.getName().toLowerCase().startsWith(args[0].toLowerCase()))
      .forEach(subCommand -> completions.add(subCommand.getName()));
   } else {
     SubCommand command = findSubCommand(args[0]);

     if (command != null) {
       return command.getCompletions(user, args);
     }
  }
  return completions;
}
```

<p>
We also need an new function.
</p>

```
private SubCommand findSubCommand(String name) {
  return SUB_COMMANDS.stream().filter(subCommand -> subCommand.getName().equalsIgnoreCase(name)).findFirst().orElse(null);
}
```

<b>Optional - SubCommand class</b>

```
@Override
public List<String> onTabComplete(CommandSender commandSender, String[] strings) {
 return Arrays.asList("example", "example2", "example3");
}
```
