## Table of contents

- [Before Using Command Framework](#before-using-command-framework)
- [Basic Command Parameters](#basic-parameters)

## Before Using Command Framework
The project isn't in the Central Repository yet, so specifying a repository is needed.<br>
To add this project as a dependency to your project, add the following to your pom.xml:

### Maven dependency

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```
```xml
<dependency>
    <groupId>com.github.Despical</groupId>
    <artifactId>CommandFramework</artifactId>
    <version>1.2.8</version>
    <scope>compile</scope>
</dependency>
```

### Gradle dependency
```
repositories {
    maven { url 'https://jitpack.io' }
}
```
```
dependencies {
    compileOnly group: "com.github.Despical", name: "CommandFramework", version: "1.2.8";
}
```

## Basic command parameters

| Parameter         | Return Type  | Optional    |   Description                                 |
| :-------:         | :---------:  | :---------: |  :---------:                                  |
| name              | String       | FALSE       |  Name of the command                          |
| permission        | String       | TRUE        |  Permission of the command                    |
| aliases           | String Array | TRUE        |  Aliases of the command                       |
| desc              | String       | TRUE        |  Description of the command                   |
| usage             | String       | TRUE        |  Usage of the command                         |
| min               | Integer      | TRUE        |  Minimum length of required<br>arguments      |
| max               | Integer      | TRUE        |  Maximum length of required<br>arguments      |
| cooldown          | Integer      | TRUE        |  Time between using command<br>again          |
| allowInfiniteArgs | Boolean      | TRUE        |  Allows command to take infinite<br>arguments |
| onlyOp            | Boolean      | TRUE        |  Only op-ed players can run<br>this command   |
| async             | Boolean      | TRUE        |  Runs the command in a new thread             |
| senderType        | SenderType   | TRUE        |  Type of sender eg. BOTH, PLAYER<br>CONSOLE   |