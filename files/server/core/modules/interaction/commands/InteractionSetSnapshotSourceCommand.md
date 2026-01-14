# server/core/modules/interaction/commands/InteractionSetSnapshotSourceCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/commands/InteractionSetSnapshotSourceCommand.java`

## Types

### class `InteractionSetSnapshotSourceCommand`

```java
public class InteractionSetSnapshotSourceCommand extends CommandBase /* */
```

#### Fields

- `EnumArgumentType<SelectInteraction.SnapshotSource> SNAPSHOT_SOURCE_ARG_TYPE`  
  _final_
- `RequiredArg<SelectInteraction.SnapshotSource> snapshotSourceArg`  
  _final_
- `SelectInteraction.SnapshotSource source`

#### Methods / Constructors

- **method** `new EnumArgumentType("server.commands.parsing.argtype.snapshotsource.name", SelectInteraction.SnapshotSource.class)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **method** `public InteractionSetSnapshotSourceCommand()`
- **ctor** `super("set", "server.commands.interaction.snapshotSource.set.desc")`

