# server/core/modules/debug/commands/DebugShapeSphereCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/debug/commands/DebugShapeSphereCommand.java`

## Types

### class `DebugShapeSphereCommand`

```java
public class DebugShapeSphereCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3f color`
- `Message MESSAGE_COMMANDS_DEBUG_SHAPE_SPHERE_SUCCESS`  
  _final_
- `Vector3d position`
- `ThreadLocalRandom random`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addSphere(world, position, color, 2.0D, 30.0F)`
- **ctor** `current()`
- **method** `public DebugShapeSphereCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPosition()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_DEBUG_SHAPE_SPHERE_SUCCESS)`
- **ctor** `super("sphere", "server.commands.debug.shape.sphere.desc")`
- **ctor** `translation("server.commands.debug.shape.sphere.success")`

