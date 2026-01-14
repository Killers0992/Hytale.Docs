# server/core/command/commands/utility/worldmap/WorldMapReloadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/worldmap/WorldMapReloadCommand.java`

## Types

### class `WorldMapReloadCommand`

```java
public class WorldMapReloadCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_WORLD_MAP_CLEAR_IMAGES`  
  _final_
- `IWorldMap worldMap`

#### Methods / Constructors

- **ctor** `catch(WorldMapLoadException e)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getGenerator(world)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_MAP_CLEAR_IMAGES)`
- **ctor** `setGenerator(worldMap)`
- **ctor** `super("reload", "server.commands.worldmap.reload.desc")`
- **ctor** `translation("server.commands.worldmap.clearimages")`
- **method** `public WorldMapReloadCommand()`

