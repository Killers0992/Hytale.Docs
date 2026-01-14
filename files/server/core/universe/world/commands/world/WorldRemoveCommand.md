# server/core/universe/world/commands/world/WorldRemoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/world/WorldRemoveCommand.java`

## Types

### class `WorldRemoveCommand`

```java
public class WorldRemoveCommand extends CommandBase /* */
```

#### Fields

- `Message MESSAGE_UNIVERSE_REMOVE_WORLD_CHANGE_DEFAULT_WORLD`  
  _final_
- `Message MESSAGE_UNIVERSE_REMOVE_WORLD_NOT_FOUND`  
  _final_
- `Message MESSAGE_UNIVERSE_REMOVE_WORLD_ONLY_ONE_WORLD_LOADED`  
  _final_
- `String name`
- `RequiredArg<String> nameArg`  
  _final_
- `CommandSender sender`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "rm" })`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `removeWorld(name)`
- **ctor** `sender()`
- **ctor** `sendMessage(MESSAGE_UNIVERSE_REMOVE_WORLD_NOT_FOUND)`
- **ctor** `sendMessage(MESSAGE_UNIVERSE_REMOVE_WORLD_ONLY_ONE_WORLD_LOADED)`
- **ctor** `sendMessage(MESSAGE_UNIVERSE_REMOVE_WORLD_CHANGE_DEFAULT_WORLD)`
- **ctor** `super("remove", "server.commands.removeworld.desc")`
- **ctor** `translation("server.universe.removeworld.notFound")`
- **ctor** `translation("server.universe.removeworld.onlyOneWorldLoaded")`
- **ctor** `translation("server.universe.removeworld.changeDefaultWorld")`
- **method** `public WorldRemoveCommand()`

