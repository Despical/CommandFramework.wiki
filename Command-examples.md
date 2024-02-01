## Table of contents

- [Registering Commands](#registering-commands)
- [Creating Command](#creating-command)
- [Creating Sub Command](#creating-sub-command)
- [Creating Tab Completions](#creating-tab-completions)
- [Creating Any Match Consumer](#creating-any-match-consumer)
- [Creating commands with @NoCommandArguments](#creating-commands-with-nocommandarguments-annotation)
- [Creating commands with custom parameters](#creating-commands-with-custom-parameters)
- [Creating commands with cooldowns](#creating-commands-with-cooldowns)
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
            desc = "Sends an example message to sender",
            usage = "/example",
            min = 1,
            max = 5,
            onlyOp = false, // this option will ignore permission if it is set
            // be careful if you are using non-thread safe operations
            // and if you want to enable option below
            async = false,
            senderType = Command.SenderType.CONSOLE
    )
    public void exampleCommand(CommandArguments arguments) {
        // And here it's all done, you've created command with properties above!
        arguments.sendMessage("This is how you can create a example command using framework.");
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

### Creating Any Match Consumer
This consumer will be executed if framework can not find any command. So, consumer can be used as to send command matches to sender.
```java
        commandFramework.setMatchFunction(arguments -> {
            if (arguments.isArgumentsEmpty()) return false;

            String label = arguments.getLabel(), arg = arguments.getArgument(0);
            
            // StringMatcher is an external class from Despical's Commons library which is not in this framework
            ListStringMatcher.Match> matches = StringMatcher.match(arg, commandFramework.getCommands().stream().map(cmd -> cmd.name().replace(label + ".", "")).collect(Collectors.toList()));

            if (!matches.isEmpty()) {
                arguments.sendMessage("Did you mean %command%?".replace("%command%", label + " " + matches.get(0).getMatch()));
                return true;
            }

            return false;
        });
````

### Creating commands with @NoCommandArguments annotation
```java
    // Use @NoCommandArguments annotation to create commands without passing parameters.
    // This annotation is highly aimed for debugging and testing purposes.
    @Command(
            name = "nocommandargs"
    )
    @NoCommandArguments
    public void noCommandArgsTest() {
        Logger.getLogger(this.getClass().getSimpleName()).info("This command is annotated with @NoCommandArguments to run without required parameters.");
    }
```
### Creating commands with custom parameters
```java
public class ExampleClass extends JavaPlugin {

    // Don't forget to shade framework in to your project
    private CommandFramework commandFramework;

    @Override
    public void onEnable() {
        // Initialize the framework before using
        commandFramework = new CommandFramework(this);
        // Adding custom parameters
        // Now all String type objects will return first argument.
        commandFramework.addCustomParameter(String.class, arguments -> arguments.getArgument(0));
        // Then this will register all the @Command methods as a command
        // so there is no necessity to add command to your plugin.yml
        commandFramework.registerCommands(this);
    }

    @Command(
            name = "customargs",
            min = 1
    )
    // Do not forget to annotate with @CustomParameters; otherwise, the method won't be registered.
    @CustomParameters
    public void customParamCommand(String firstParameter, CommandArguments arguments) {
        // CommandArguments parameter can be added to anywhere in method as a parameter.
        arguments.sendMessage("First parameter is " + firstParameter);
    }
}
```

### Creating commands with cooldowns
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
	@Command(
		name = "test"
	)
	@Cooldown(
		cooldown = 10,
		timeUnit = TimeUnit.SECONDS, // default is seconds
		bypassPerm = "cooldown.bypass",
		overrideConsole = true
	)
	public void testCommand(CommandArguments arguments) {
		arguments.sendMessage("Test message.");
	}
}
```

### Example Usage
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
            desc = "Sends an example message to sender",
            usage = "/example",
            min = 1,
            max = 5,
            onlyOp = false, // this option will ignore permission if it is set
            // be careful if you are using non-thread safe operations
            // and if you want to enable option below
            async = false,
            senderType = Command.SenderType.CONSOLE
    )
    public void exampleCommand(CommandArguments arguments) {
        // CommandArguments class contains basic things related Bukkit commands
        // And here it's all done, you've created command with properties above!
        arguments.sendMessage("This is how you can create a example command using framework.");
    }

    // Aliases don't need to be same with the command above
    @Completer(
              name = "example",
              aliases = {"firstAlias", "secondAlias"}
    )
    public List<String> exampleCommandCompletion(CommandArguments arguments) {
        // And you've created a tab completion for the command above
        return Arrays.asList("first", "second", "third");
    }
}
```