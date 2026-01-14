# server/core/command/commands/player/camera/PlayerCameraTopdownCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/camera/PlayerCameraTopdownCommand.java`

## Types

### class `PlayerCameraTopdownCommand`

```java
public class PlayerCameraTopdownCommand extends AbstractTargetPlayerCommand
```

#### Fields

- `ServerCameraSettings cameraSettings`
- `Message MESSAGE_COMMANDS_CAMERA_TOPDOWN_SUCCESS`  
  _final_

#### Methods / Constructors

- **method** `new Direction(0.0F, -1.5707964F, 0.0F)`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public PlayerCameraTopdownCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CAMERA_TOPDOWN_SUCCESS)`
- **method** `new ServerCameraSettings()`
- **ctor** `super("topdown", "server.commands.camera.topdown.desc")`
- **ctor** `translation("server.commands.camera.topdown.success")`
- **method** `new Vector3f(0.0F, 1.0F, 0.0F)`

