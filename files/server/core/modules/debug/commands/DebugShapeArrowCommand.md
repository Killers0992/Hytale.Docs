# server/core/modules/debug/commands/DebugShapeArrowCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/debug/commands/DebugShapeArrowCommand.java`

## Types

### class `DebugShapeArrowCommand`

```java
public class DebugShapeArrowCommand extends AbstractPlayerCommand
```

#### Fields

- `Vector3f color`
- `float eyeHeight`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `float lookPitch`
- `float lookYaw`
- `Matrix4d matrix`
- `Message MESSAGE_COMMANDS_DEBUG_SHAPE_ARROW_SUCCESS`  
  _final_
- `Model model`
- `ModelComponent modelComponent`
- `Player playerComponent`
- `Vector3d pos`
- `ThreadLocalRandom random`
- `Matrix4d tmp`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addArrow(world, matrix, color, 1.0D, 30.0F, true)`
- **ctor** `current()`
- **method** `public DebugShapeArrowCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getModel()`
- **ctor** `getPitch()`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `getYaw()`
- **ctor** `identity()`
- **method** `new Matrix4d()`
- **method** `new Matrix4d()`
- **ctor** `rotateAxis(-lookYaw, 0.0D, 1.0D, 0.0D, tmp)`
- **ctor** `rotateAxis(1.5707963267948966D - lookPitch, 1.0D, 0.0D, 0.0D, tmp)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_DEBUG_SHAPE_ARROW_SUCCESS)`
- **ctor** `super("arrow", "server.commands.debug.shape.arrow.desc")`
- **ctor** `translate(pos.x, pos.y + eyeHeight, pos.z)`
- **ctor** `translation("server.commands.debug.shape.arrow.success")`

