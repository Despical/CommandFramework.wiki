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
    <version>1.0.0</version>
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
    compileOnly group: "com.github.Despical", name: "CommandFramework", version: "1.0.0";
}
```

## Basic command parameters

| Parameter  | Return Type  | Description         |
| :-------   | :---------:  | :---------:         |
| name       | String       | Name of the command |
| permission | String       | Permission of the command  |
| aliases    | String Array | Aliases of the command |
| desc       | String       | Description of the command |
| usage      | String       | Usage of the command |
| min        | Integer      | Minimum length of required<br>arguments |
| max        | Integer      | Maximum length of required<br>arguments |
| cooldown   | Integer      | Time between using command<br>again |
| senderType | SenderType   | Type of sender eg. BOTH, PLAYER<br>CONSOLE |