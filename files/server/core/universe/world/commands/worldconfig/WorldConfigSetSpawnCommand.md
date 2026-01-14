# server/core/universe/world/commands/worldconfig/WorldConfigSetSpawnCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/worldconfig/WorldConfigSetSpawnCommand.java`

## Types

### class `WorldConfigSetSpawnCommand`

```java
public class WorldConfigSetSpawnCommand extends AbstractWorldCommand
```

#### Fields

- `DecimalFormat DECIMAL`  
  _final_
- `HeadRotation headRotationComponent`
- `Message MESSAGE_COMMANDS_ERROR_PROVIDE_POSITION`  
  _final_
- `Ref<EntityStore> playerRef`
- `Ref<EntityStore> playerRef`
- `Vector3d position`
- `OptionalArg<RelativeDoublePosition> positionArg`  
  _final_
- `RelativeDoublePosition relativePosition`
- `Vector3f rotation`
- `DefaultArg<Vector3f> rotationArg`  
  _final_
- `Transform transform`
- `TransformComponent transformComponent`
- `WorldConfig worldConfig`

#### Methods / Constructors

- **ctor** `clone()`
- **method** `new DecimalFormat("#.###")`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_ERROR_PROVIDE_POSITION)`
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_ERROR_PROVIDE_POSITION)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getRotation()`
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `super("setspawn", "server.commands.world.config.setspawn.desc")`
- **method** `new Transform(position, rotation)`
- **ctor** `translation("server.commands.errors.providePosition")`
- **ctor** `withDefaultArg("rotation", "server.commands.world.config.setspawn.rotation.desc", ArgTypes.ROTATION, Vector3f.FORWARD, "server.commands.world.config.setspawn.rotation.default.desc")`
- **ctor** `withOptionalArg("position", "server.commands.world.config.setspawn.position.desc", ArgTypes.RELATIVE_POSITION)`
- **method** `public WorldConfigSetSpawnCommand()`

