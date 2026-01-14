# server/core/command/commands/utility/worldmap/WorldMapUndiscoverCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/worldmap/WorldMapUndiscoverCommand.java`

## Types

### class `WorldMapUndiscoverCommand`

```java
public class WorldMapUndiscoverCommand extends AbstractPlayerCommand
```

#### Fields

- `BiomeData> biomeDataMap`
- `Message MESSAGE_COMMANDS_WORLD_MAP_ALL_ZONES_REMOVED_FROM_DISCOVERED`  
  _final_
- `Player player`
- `Player player`
- `Player playerComponent`
- `boolean removed`
- `OptionalArg<String> zoneArg`  
  _final_
- `String zoneName`
- `Set<String> zoneNames`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `if(biomeDataMap == null)`
- **ctor** `if(player != null)`
- **ctor** `if(player != null)`
- **ctor** `if(playerComponent != null)`
- **ctor** `if(removed)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_MAP_ALL_ZONES_REMOVED_FROM_DISCOVERED)`
- **ctor** `super("undiscover", "server.commands.worldmap.undiscover.desc")`
- **ctor** `translation("server.commands.worldmap.allZonesRemovedFromDiscovered")`
- **ctor** `undiscoverZone(world, zoneName)`
- **ctor** `undiscoverZones(world, zoneNames)`
- **method** `public WorldMapUndiscoverCommand()`

