# server/core/command/commands/player/viewradius/PlayerViewRadiusGetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/viewradius/PlayerViewRadiusGetCommand.java`

## Types

### class `PlayerViewRadiusGetCommand`

```java
public class PlayerViewRadiusGetCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `int clientViewRadiusChunks`
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `Player playerComponent`
- `int viewRadiusBlocks`
- `int viewRadiusChunks`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getClientViewRadius()`
- **ctor** `getViewRadius()`
- **method** `public PlayerViewRadiusGetCommand()`
- **ctor** `super("get", "server.commands.player.viewradius.get.desc")`

