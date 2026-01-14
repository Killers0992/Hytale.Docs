# server/core/command/commands/player/camera/PlayerCameraDemoActivateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/camera/PlayerCameraDemoActivateCommand.java`

## Types

### class `PlayerCameraDemoActivateCommand`

```java
public class PlayerCameraDemoActivateCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_CAMERA_DEMO_ENABLED`  
  _final_

#### Methods / Constructors

- **ctor** `activate()`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public PlayerCameraDemoActivateCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CAMERA_DEMO_ENABLED)`
- **ctor** `super("activate", "server.commands.camera.demo.activate.desc")`
- **ctor** `translation("server.commands.camera.demo.enabled")`

