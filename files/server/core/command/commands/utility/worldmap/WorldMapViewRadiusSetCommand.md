# server/core/command/commands/utility/worldmap/WorldMapViewRadiusSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/worldmap/WorldMapViewRadiusSetCommand.java`

## Types

### class `WorldMapViewRadiusSetCommand`

```java
public class WorldMapViewRadiusSetCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `boolean bypass`
- `FlagArg bypassArg`  
  _final_
- `Player playerComponent`
- `RequiredArg<Integer> radiusArg`  
  _final_
- `int viewRadius`

#### Methods / Constructors

- **ctor** `booleanValue()`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `if(viewRadius < 0)`
- **ctor** `if(viewRadius > 512 && !bypass)`
- **ctor** `intValue()`
- **ctor** `setPermission("server.commands.worldmap.viewradius.set.bypass")`
- **ctor** `super("set", "server.commands.worldmap.viewradius.set.desc")`
- **method** `public WorldMapViewRadiusSetCommand()`

