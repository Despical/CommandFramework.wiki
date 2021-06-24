## Table of contents

- [Registering Commands](#registering-commands)
- [Creating Command](#creating-command)
- [Creating Sub Command](#creating-sub-command)
- [Creating Tab Completions](#creating-tab-completions)
- [Creating Any Match Consumer](#creating-any-match-consumer)
- [Example Usage](#example-usage)

### Registering Commands
Create an `CommandFramework` object using the constructor then register the commands using `CommandFramework#registerCommands` method, then framework will register all the methods that have `Command` or `Completer` annotations and `CommandArguments` parameter as a command in the class.
```java
public class ExampleClass extends JavaPlugin {

    // Don't forget to shade framework in to your project
    private CommandFramework commandFramework;

    @Override
    public void onEnable() {
        // Initialize the framework before using
        commandFramework = new CommandFramework(this);

        // Then this will register all the @Command methods as a command
        // so there is no necessity to add command to your plugin.yml
        commandFramework.registerCommands(this);
    }
}
```

### Creating Command
Before creating commands, you must create a method body, then annotate the `Command` and don't forget to add `CommandArguments` as a parameter to your method. If you don't know what are the attributes that you can change, take a look at [Commands](https://github.com/Despical/CommandFramework/wiki/Commands) page.
```java
    // Before creating command the method must only have
    // CommandArguments parameter and also @Command annotation
    @Command(
            name = "example",
            aliases = {"firstAlias", "secondAlias"},
            permission = "example.permission",
            description = "Sends an example message to sender",
            usage = "/example",
            min = 1,
            max = 5,
            cooldown = 10,
            senderType = Command.SenderType.CONSOLE
    )
    public void exampleCommandMethod(CommandArguments arguments) {
        // we've created a command with properties as we stated above
        // and now you can write your code here
    }
}
```

### Creating Sub Command
Sub commands are separated by dots. For example if command is "one.two.three" then `"one"` will be the first part of the command, `"two"` is the second and `"three"` is the third. So the command will be `"one two three <other arguments if there are>"` and the command arguments will be splitted after sub commands like if the command is `"one two three four five"` then the command arguments will be `[four, five]`.
```java
    // Before creating command the method must only have
    // CommandArguments parameter and also @Command annotation
    @Command(
            name = "example.subcommand"
    )
    public void exampleSubCommandMethod(CommandArguments arguments) {
        // we've created a sub command named "example subcommand"
        // and now you can write your code here
    }
}
```

### Creating Tab Completions
Before creating a tab completion, create a method body with `List<String>` return type or any other implementation of it but List is recommended and do not use the raw type. Then annotate the `Completer` and don't forget to add `CommandArguments` as a parameter to your method. Tab completions also support sub commands as the normal commands too. For example command's name can be `"command.subcommand"` and command will be `"command subcommand <completions>"`
```java
    // Aliases don't need to be same as the target command's
    @Completer(
               name = "example",
               aliases = {"firstAlias", "secondAlias"}
    )
    public List<String> exampleCommandCompletion(CommandArguments arguments) {
        // and we've created a tab completion for the target command
        return Arrays.asList("first", "second", "third");
    }
```

## Creating Any Match Consumer
This consumer will be executed if framework can not find any command. So, consumer can be used as to send command matches to sender.
```java
        commandFramework.setAnyMatch(arguments -> {
            if (arguments.isArgumentsEmpty()) return;

            String label = arguments.getLabel(), arg = arguments.getArgument(0);
            
            // StringMatcher is an external class from Despical's Commons library which is not in this framework
            ListStringMatcher.Match> matches = StringMatcher.match(arg, commandFramework.getCommands().stream().map(cmd -> cmd.name().replace(label + ".", "")).collect(Collectors.toList()));

            if (!matches.isEmpty()) {
                arguments.sendMessage("Did you mean %command%?").replace("%command%", label + " " + matches.get(0).getMatch());
            }
        });
````

## Example Usage
```java
public class ExampleClass extends JavaPlugin {

    // Don't forget to shade framework in to your project
    private CommandFramework commandFramework;

    @Override
    public void onEnable() {
        // Initialize the framework before using
        commandFramework = new CommandFramework(this);

        // Then this will register all the @Command methods as a command
        // so there is no necessity to add command to your plugin.yml
        commandFramework.registerCommands(this);
    }

    // Before creating command the method must only have
    // CommandArguments parameter and also @Command annotation
    @Command(
            name = "example",
            aliases = {"firstAlias", "secondAlias"},
            permission = "example.permission",
            description = "Sends an example message to sender",
            usage = "/example",
            min = 1,
            max = 5,
            cooldown = 10,
            senderType = Command.SenderType.CONSOLE
    )
    public void exampleCommandMethod(CommandArguments arguments) {
        // CommandArguments class contains basic things related Bukkit commands
        CommandSender sender = arguments.getSender();
        // And here it's all done, you've created command with properties above!
        sender.sendMessage("This is how you can create a example command using framework.");
    }

    // Aliases don't need to be same with the command above
    @Completer(name = "example", aliases = {"firstAlias", "secondAlias"})
    public List<String> exampleCommandCompletion(CommandArguments arguments) {
        // And you've created a tab completion for the command above
        return Arrays.asList("first", "second", "third");
    }
}
```