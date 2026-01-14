# server/core/command/commands/world/entity/snapshot/EntitySnapshotLengthCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/snapshot/EntitySnapshotLengthCommand.java`

## Types

### class `EntitySnapshotLengthCommand`

```java
public class EntitySnapshotLengthCommand extends CommandBase /* */
```

#### Fields

- `RequiredArg<Integer> lengthArg`  
  _final_
- `int lengthMs`
- `long millis`

#### Methods / Constructors

- **method** `public EntitySnapshotLengthCommand()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `intValue()`
- **ctor** `super("length", "server.commands.entity.snapshot.length.desc")`
- **ctor** `toMillis(SnapshotSystems.HISTORY_LENGTH_NS)`
- **ctor** `toNanos(lengthMs)`

