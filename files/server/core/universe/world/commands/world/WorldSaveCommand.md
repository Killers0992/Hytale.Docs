# server/core/universe/world/commands/world/WorldSaveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/world/WorldSaveCommand.java`

## Types

### class `WorldSaveCommand`

```java
public class WorldSaveCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `CompletableFuture[] completableFutures`
- `Message MESSAGE_COMMANDS_WORLD_SAVE_NO_WORLD_SPECIFIED`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_SAVE_SAVING_ALL`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_SAVE_SAVING_ALL_DONE`  
  _final_
- `FlagArg saveAllFlag`  
  _final_
- `World world`
- `OptionalArg<World> worldArg`  
  _final_

#### Methods / Constructors

- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getProcessed(context)`
- **method** `return saveAllWorlds(context)`
- **method** `CompletableFuture<Void> saveAllWorlds(@Nonnull CommandContext context)`  
  _private_
- **method** `CompletableFuture<Void> saveWorld(@Nonnull World world)`  
  _static_
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_SAVE_NO_WORLD_SPECIFIED)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_SAVE_SAVING_ALL)`
- **ctor** `super("save", "server.commands.world.save.desc", true)`
- **ctor** `toArray(x$0 -> new CompletableFuture[x$0])`
- **ctor** `translation("server.commands.world.save.noWorldSpecified")`
- **ctor** `translation("server.commands.world.save.savingAll")`
- **ctor** `translation("server.commands.world.save.savingAllDone")`
- **ctor** `withFlagArg("all", "server.commands.world.save.all.desc")`
- **method** `public WorldSaveCommand()`

