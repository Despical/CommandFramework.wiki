> [!IMPORTANT]  
> The Wiki has been moved! You can now find it here: https://docs.despical.dev/command-framework/
>
> This particulare page can be found here: https://docs.despical.dev/command-framework/command-basics/

## Table of Contents

- [Getting Started with Command Framework](#getting-started-with-command-framework)
- [Adding Command Framework to Your Project](#adding-command-framework-to-your-project)
- [Basic Command Parameters](#basic-command-parameters)

## Getting Started with Command Framework
To add this project as a dependency, include the following in your `pom.xml`:

### Adding Command Framework to Your Project

#### Maven Dependency

```xml
<dependency>
    <groupId>dev.despical</groupId>
    <artifactId>command-framework</artifactId>
    <version>1.5.8</version>
</dependency>
```

#### Gradle dependency
```gradle
dependencies {
    implementation 'dev.despical:command-framework:1.5.8'
}
```

## Basic Command Parameters
This section outlines the essential parameters you can use to define commands within the Command Framework.<br>
Each parameter allows for customization of command behavior and usage.

| Parameter         | Return Type  | Optional    |   Description                                 |
| :-------:         | :---------:  | :---------: |  :-----------------------------------------   |
| name              | String       | FALSE       |  Name of the command                          |
| fallbackPrefix    | String       | TRUE        |  A prefix which is prepended to the command with a ':' one or more times to make the command unique. |
| permission        | String       | TRUE        |  Permission required to execute the command   |
| aliases           | String Array | TRUE        |  Alternative names for the command            |
| desc              | String       | TRUE        |  Brief description of the command                   |
| usage             | String       | TRUE        |  How to usage the command                         |
| min               | Integer      | TRUE        |  Minimum number of required arguments      |
| max               | Integer      | TRUE        |  Maximum number of required arguments      |
| onlyOp            | Boolean      | TRUE        |  Whether only operator (op-ed) players can run<br> this command   |
| async             | Boolean      | TRUE        |  If true, executes the command in a new thread, preventing main thread blockage. Ideal for time-consuming tasks. |
| senderType        | SenderType   | TRUE        |  Type of sender (e.g., BOTH, PLAYER, CONSOLE)   |