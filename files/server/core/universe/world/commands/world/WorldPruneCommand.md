# server/core/universe/world/commands/world/WorldPruneCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/world/WorldPruneCommand.java`

## Types

### class `WorldPruneCommand`

```java
public class WorldPruneCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `World defaultWorld`
- `Message MESSAGE_COMMANDS_WORLD_PRUNE_NONE_TO_PRUNE`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_PRUNE_PRUNE_ERROR`  
  _final_
- `CommandSender sender`
- `Set<String> toRemove`
- `World> worlds`

#### Methods / Constructors

- **ctor** `add(worldKey)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getDefaultWorld()`
- **ctor** `getWorlds()`
- **ctor** `sender()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_PRUNE_NONE_TO_PRUNE)`
- **ctor** `setDeleteOnRemove(true)`
- **ctor** `super("prune", "server.commands.world.prune.desc", true)`
- **ctor** `translation("server.commands.world.prune.noneToPrune")`
- **ctor** `translation("server.commands.world.prune.pruneError")`
- **method** `public WorldPruneCommand()`

