# server/core/command/commands/utility/worldmap/WorldMapDiscoverCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/worldmap/WorldMapDiscoverCommand.java`

## Types

### class `WorldMapDiscoverCommand`

```java
public class WorldMapDiscoverCommand extends AbstractPlayerCommand
```

#### Fields

- `boolean added`
- `BiomeData> biomeDataMap`
- `Message MESSAGE_COMMANDS_WORLD_MAP_ALL_ZONES_DISCOVERED`  
  _final_
- `Player player`
- `Player player`
- `Player playerComponent`
- `OptionalArg<String> zoneArg`  
  _final_
- `String zoneName`
- `Set<String> zoneNames`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "disc" })`
- **ctor** `discoverZone(world, zoneName)`
- **ctor** `discoverZones(world, zoneNames)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `if(biomeDataMap == null)`
- **ctor** `if(added)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_WORLD_MAP_ALL_ZONES_DISCOVERED)`
- **ctor** `super("discover", "server.commands.worldmap.discover.desc")`
- **ctor** `translation("server.commands.worldmap.allZonesDiscovered")`
- **method** `public WorldMapDiscoverCommand()`

