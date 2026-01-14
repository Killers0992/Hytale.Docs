# server/spawning/commands/SpawnMarkersCommand$DisableCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/commands/SpawnMarkersCommand$DisableCommand.java`

## Types

### class `DisableCommand`

```java
class DisableCommand extends AbstractWorldCommand /* */
```

#### Fields

- `WorldConfig worldConfig`

#### Methods / Constructors

- **method** `public DisableCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `setIsSpawnMarkersEnabled(false)`
- **ctor** `super("disable", "server.commands.spawning.markers.disable.desc")`

