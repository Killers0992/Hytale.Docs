# server/core/command/commands/player/camera/PlayerCameraResetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/camera/PlayerCameraResetCommand.java`

## Types

### class `PlayerCameraResetCommand`

```java
public class PlayerCameraResetCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_CAMERA_RESET_SUCCESS`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public PlayerCameraResetCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CAMERA_RESET_SUCCESS)`
- **ctor** `super("reset", "server.commands.camera.reset.desc")`
- **ctor** `translation("server.commands.camera.reset.success")`

