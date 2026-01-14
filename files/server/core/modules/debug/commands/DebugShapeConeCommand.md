# server/core/modules/debug/commands/DebugShapeConeCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/debug/commands/DebugShapeConeCommand.java`

## Types

### class `DebugShapeConeCommand`

```java
public class DebugShapeConeCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3f color`
- `Message MESSAGE_COMMANDS_DEBUG_SHAPE_CONE_SUCCESS`  
  _final_
- `Vector3d position`
- `ThreadLocalRandom random`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addCone(world, position, color, 2.0D, 30.0F)`
- **ctor** `current()`
- **method** `public DebugShapeConeCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPosition()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_DEBUG_SHAPE_CONE_SUCCESS)`
- **ctor** `super("cone", "server.commands.debug.shape.cone.desc")`
- **ctor** `translation("server.commands.debug.shape.cone.success")`

