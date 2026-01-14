# server/core/command/commands/player/viewradius/PlayerViewRadiusSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/viewradius/PlayerViewRadiusSetCommand.java`

## Types

### class `PlayerViewRadiusSetCommand`

```java
public class PlayerViewRadiusSetCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `FlagArg blocksArg`  
  _final_
- `boolean bypass`
- `FlagArg bypassArg`  
  _final_
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `int maxViewRadius`
- `boolean measureInBlocks`
- `Player playerComponent`
- `RequiredArg<String> radiusArg`  
  _final_
- `String radiusInput`
- `int value`
- `int viewRadiusBlocks`
- `int viewRadiusChunks`

#### Methods / Constructors

- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `catch(NumberFormatException e)`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getMaxViewRadius()`
- **ctor** `if(viewRadiusChunks > maxViewRadius && !bypass)`
- **ctor** `parseInt(radiusInput)`
- **method** `public PlayerViewRadiusSetCommand()`
- **ctor** `setClientViewRadius(viewRadiusChunks)`
- **ctor** `super("set", "server.commands.player.viewradius.set.desc")`
- **ctor** `withFlagArg("blocks", "server.commands.player.viewradius.set.blocks.desc")`
- **ctor** `withFlagArg("bypass", "server.commands.player.viewradius.set.bypass.desc")`

