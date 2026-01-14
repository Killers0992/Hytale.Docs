# server/core/modules/debug/commands/DebugShapeCubeCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/debug/commands/DebugShapeCubeCommand.java`

## Types

### class `DebugShapeCubeCommand`

```java
public class DebugShapeCubeCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3f color`
- `Message MESSAGE_COMMANDS_DEBUG_SHAPE_CUBE_SUCCESS`  
  _final_
- `Vector3d position`
- `ThreadLocalRandom random`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addCube(world, position, color, 2.0D, 30.0F)`
- **ctor** `current()`
- **method** `public DebugShapeCubeCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPosition()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_DEBUG_SHAPE_CUBE_SUCCESS)`
- **ctor** `super("cube", "server.commands.debug.shape.cube.desc")`
- **ctor** `translation("server.commands.debug.shape.cube.success")`

