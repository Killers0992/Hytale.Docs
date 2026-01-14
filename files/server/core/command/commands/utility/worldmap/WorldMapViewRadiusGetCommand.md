# server/core/command/commands/utility/worldmap/WorldMapViewRadiusGetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/worldmap/WorldMapViewRadiusGetCommand.java`

## Types

### class `WorldMapViewRadiusGetCommand`

```java
public class WorldMapViewRadiusGetCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `int effectiveRadius`
- `Integer override`
- `Player playerComponent`
- `WorldMapTracker worldMapTracker`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getEffectiveViewRadius(world)`
- **ctor** `getViewRadiusOverride()`
- **ctor** `getWorldMapTracker()`
- **ctor** `if(override != null)`
- **ctor** `super("get", "server.commands.worldmap.viewradius.get.desc")`
- **method** `public WorldMapViewRadiusGetCommand()`

