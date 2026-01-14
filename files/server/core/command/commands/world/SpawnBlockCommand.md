# server/core/command/commands/world/SpawnBlockCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/SpawnBlockCommand.java`

## Types

### class `SpawnBlockCommand`

```java
public class SpawnBlockCommand extends AbstractWorldCommand /* */
```

#### Fields

- `RequiredArg<String> blockArg`  
  _final_
- `Holder<EntityStore> blockEntityHolder`
- `String blockTypeKey`
- `String entityIdString`
- `Vector3d position`
- `RequiredArg<RelativeDoublePosition> positionArg`  
  _final_
- `Vector3f rotation`
- `DefaultArg<Vector3f> rotationArg`  
  _final_
- `TimeResource timeResource`
- `TransformComponent transformComponent`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `addEntity(blockEntityHolder, AddReason.SPAWN)`
- **ctor** `assembleDefaultBlockEntity(timeResource, blockTypeKey, position)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `setPosition(position)`
- **ctor** `setRotation(rotation)`
- **method** `public SpawnBlockCommand()`
- **ctor** `super("spawnblock", "server.commands.spawnblock.desc")`
- **ctor** `toString()`
- **ctor** `withDefaultArg("rotation", "server.commands.spawnblock.arg.rotation.desc", ArgTypes.ROTATION, Vector3f.FORWARD, "server.commands.spawnblock.arg.rotation.desc")`
- **ctor** `withRequiredArg("position", "server.commands.spawnblock.arg.position.desc", ArgTypes.RELATIVE_POSITION)`

