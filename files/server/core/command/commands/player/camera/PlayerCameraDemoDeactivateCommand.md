# server/core/command/commands/player/camera/PlayerCameraDemoDeactivateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/camera/PlayerCameraDemoDeactivateCommand.java`

## Types

### class `PlayerCameraDemoDeactivateCommand`

```java
public class PlayerCameraDemoDeactivateCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_CAMERA_DEMO_DISABLED`  
  _final_

#### Methods / Constructors

- **ctor** `deactivate()`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public PlayerCameraDemoDeactivateCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CAMERA_DEMO_DISABLED)`
- **ctor** `super("deactivate", "server.commands.camera.demo.deactivate.desc")`
- **ctor** `translation("server.commands.camera.demo.disabled")`

