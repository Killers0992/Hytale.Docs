# builtin/instances/command/InstanceSpawnCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/command/InstanceSpawnCommand.java`

## Types

### class `InstanceSpawnCommand`

```java
public class InstanceSpawnCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `TransformComponent headRotationComponent`
- `String instanceName`
- `RequiredArg<String> instanceNameArg`  
  _final_
- `CompletableFuture<World> instanceWorld`
- `Vector3d position`
- `OptionalArg<RelativeDoublePosition> positionArg`  
  _final_
- `Transform returnLocation`
- `DefaultArg<Vector3f> rotationArg`  
  _final_
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "sp" })`
- **ctor** `clone()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getPosition()`
- **method** `Vector3f getSpawnRotation(@Nonnull Ref<EntityStore> ref, @Nonnull CommandContext context, @Nonnull DefaultArg<Vector3f> rotationArg, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `public InstanceSpawnCommand()`
- **ctor** `spawnInstance(instanceName, world, returnLocation)`
- **ctor** `super("spawn", "server.commands.instances.spawn.desc")`
- **ctor** `withDefaultArg("rotation", "server.commands.instances.spawn.arg.rotation", ArgTypes.ROTATION, Vector3f.FORWARD, "server.commands.instances.spawn.arg.rotation.default")`
- **ctor** `withOptionalArg("position", "server.commands.instances.spawn.arg.position", ArgTypes.RELATIVE_POSITION)`

