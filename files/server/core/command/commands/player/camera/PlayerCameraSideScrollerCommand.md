# server/core/command/commands/player/camera/PlayerCameraSideScrollerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/camera/PlayerCameraSideScrollerCommand.java`

## Types

### class `PlayerCameraSideScrollerCommand`

```java
public class PlayerCameraSideScrollerCommand extends AbstractTargetPlayerCommand
```

#### Fields

- `ServerCameraSettings cameraSettings`
- `Message MESSAGE_COMMANDS_CAMERA_SIDESCROLLER_SUCCESS`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public PlayerCameraSideScrollerCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_CAMERA_SIDESCROLLER_SUCCESS)`
- **method** `new ServerCameraSettings()`
- **ctor** `super("sidescroller", "server.commands.camera.sidescroller.desc")`
- **ctor** `translation("server.commands.camera.sidescroller.success")`
- **method** `new Vector3f(1.0F, 1.0F, 0.0F)`
- **method** `new Vector3f(0.0F, 0.0F, 1.0F)`

