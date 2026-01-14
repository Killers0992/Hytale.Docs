# server/spawning/commands/SpawnCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/commands/SpawnCommand.java`

## Types

### class `SpawnCommand`

```java
public class SpawnCommand extends AbstractCommandCollection /* */
```

#### Fields

- `WorldConfig worldConfig`
- `WorldConfig worldConfig`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "sp" })`
- **method** `public DisableCommand()`
- **method** `public EnableCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getWorldConfig()`
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `setSpawningNPC(true)`
- **ctor** `setSpawningNPC(false)`
- **method** `public SpawnCommand()`
- **ctor** `super("spawning", "server.commands.spawning.desc")`
- **ctor** `super("enable", "server.commands.spawning.enable.desc")`
- **ctor** `super("disable", "server.commands.spawning.disable.desc")`

### class `EnableCommand`

```java
static class EnableCommand extends AbstractWorldCommand /* */
```

#### Fields

- `WorldConfig worldConfig`

#### Methods / Constructors

- **method** `public EnableCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `setSpawningNPC(true)`
- **ctor** `super("enable", "server.commands.spawning.enable.desc")`

### class `DisableCommand`

```java
static class DisableCommand extends AbstractWorldCommand /* */
```

#### Fields

- `WorldConfig worldConfig`

#### Methods / Constructors

- **method** `public DisableCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `setSpawningNPC(false)`
- **ctor** `super("disable", "server.commands.spawning.disable.desc")`

