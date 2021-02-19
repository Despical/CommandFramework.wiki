## Table of contents

- [Creating Command](#creating-command)
- [Creating Sub Command](#creating-sub-command)
- [Creating Tab Completions](#creating-tab-completions)

### Creating command
Before creating commands, you must create a method body, then annotate the `Command` and don't forget to add `CommandArguments` as a parameter to your method. If you don't know what are the attributes thay you can change, take a look at [Commands](https://github.com/Despical/CommandFramework/wiki/Commands) page.
```java
    // Before creating command the method must only have
    // CommandArguments parameter and also @Command annotation
    @Command(name = "example",
            aliases = {"firstAlias", "secondAlias"},
            permission = "example.permission",
            description = "Sends an example message to sender",
            usage = "/example",
            min = 1,
            max = 5,
            cooldown = 10,
            senderType = Command.SenderType.CONSOLE)
    public void exampleCommandMethod(CommandArguments arguments) {
        // we've created a command with properties as we stated above
        // and now you can write your code here
    }
}
```

### Creating sub command
Sub commands are separated by dots. For example if command is "one.two.three" then `"one"` will be the first part of the command, `"two"` is the second and `"three"` is the third. So the command will be `"one two three <other arguments if there are>"` and the command arguments will be splitted after sub commands like if the command is `"one two three four five"` then the command arguments will be `[four, five]`.
```java
    // Before creating command the method must only have
    // CommandArguments parameter and also @Command annotation
    @Command(name = "example.subcommand")
    public void exampleSubCommandMethod(CommandArguments arguments) {
        // we've created a sub command named "example subcommand"
        // and now you can write your code here
    }
}
```

### Creating tab completions
Before creating a tab completion, create a method body with `List<String>` return type or any other implementation of it but List is recommended and do not use the raw type. Then annotate the `Completer` and don't forget to add `CommandArguments` as a parameter to your method. Tab completions also support sub commands as the normal commands too. For example command's name can be `"command.subcommand"` and command will be `"command subcommand <completions>"`
```java
    // Aliases don't need to be same as the target command's
    @Completer(name = "example", aliases = {"firstAlias", "secondAlias"})
    public List<String> exampleCommandCompletion(CommandArguments arguments) {
        // and we've created a tab completion for the target command
        return Arrays.asList("first", "second", "third");
    }
```