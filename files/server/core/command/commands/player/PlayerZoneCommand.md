# server/core/command/commands/player/PlayerZoneCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/PlayerZoneCommand.java`

## Types

### class `PlayerZoneCommand`

```java
public class PlayerZoneCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `String currentBiome`
- `WorldMapTracker.ZoneDiscoveryInfo currentZone`
- `Message MESSAGE_NO_DATA`  
  _final_
- `Player playerComponent`
- `WorldMapTracker worldMapTracker`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getCurrentBiomeName()`
- **ctor** `getCurrentZone()`
- **ctor** `getWorldMapTracker()`
- **ctor** `if(currentZone == null || currentBiome == null)`
- **method** `public PlayerZoneCommand()`
- **ctor** `sendMessage(MESSAGE_NO_DATA)`
- **ctor** `super("zone", "server.commands.player.zone.desc")`
- **ctor** `translation("server.commands.player.zone.noData")`

