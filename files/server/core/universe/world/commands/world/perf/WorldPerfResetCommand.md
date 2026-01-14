# server/core/universe/world/commands/world/perf/WorldPerfResetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/world/perf/WorldPerfResetCommand.java`

## Types

### class `WorldPerfResetCommand`

```java
public class WorldPerfResetCommand extends AbstractWorldCommand /* */
```

#### Fields

- `FlagArg allFlag`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_PERF_RESET_ALL`  
  _final_

#### Methods / Constructors

- **ctor** `clearMetrics()`
- **method** `void execute(@NonNullDecl CommandContext context, @NonNullDecl World world, @NonNullDecl Store<EntityStore> store)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_PERF_RESET_ALL)`
- **ctor** `super("reset", "server.commands.world.perf.reset.desc")`
- **ctor** `translation("server.commands.world.perf.reset.all")`
- **ctor** `withFlagArg("all", "server.commands.world.perf.reset.all.desc")`
- **method** `public WorldPerfResetCommand()`

