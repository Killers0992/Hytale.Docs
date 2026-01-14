# server/core/command/commands/utility/worldmap/WorldMapClearMarkersCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/worldmap/WorldMapClearMarkersCommand.java`

## Types

### class `WorldMapClearMarkersCommand`

```java
public class WorldMapClearMarkersCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_WORLD_MAP_MARKERS_CLEARED`  
  _final_
- `PlayerWorldData perWorldData`
- `Player playerComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_MAP_MARKERS_CLEARED)`
- **ctor** `setWorldMapMarkers(null)`
- **ctor** `super("clearmarkers", "server.commands.worldmap.clearmarkers.desc")`
- **ctor** `translation("server.commands.worldmap.markersCleared")`
- **method** `public WorldMapClearMarkersCommand()`

