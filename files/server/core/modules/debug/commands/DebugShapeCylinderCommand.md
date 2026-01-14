# server/core/modules/debug/commands/DebugShapeCylinderCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/debug/commands/DebugShapeCylinderCommand.java`

## Types

### class `DebugShapeCylinderCommand`

```java
public class DebugShapeCylinderCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3f color`
- `Message MESSAGE_COMMANDS_DEBUG_SHAPE_CYLINDER_SUCCESS`  
  _final_
- `Vector3d position`
- `ThreadLocalRandom random`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addCylinder(world, position, color, 2.0D, 30.0F)`
- **ctor** `current()`
- **method** `public DebugShapeCylinderCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPosition()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_DEBUG_SHAPE_CYLINDER_SUCCESS)`
- **ctor** `super("cylinder", "server.commands.debug.shape.cylinder.desc")`
- **ctor** `translation("server.commands.debug.shape.cylinder.success")`

