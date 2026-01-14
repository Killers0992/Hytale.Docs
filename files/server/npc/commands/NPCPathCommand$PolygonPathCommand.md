# server/npc/commands/NPCPathCommand$PolygonPathCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCPathCommand$PolygonPathCommand.java`

## Types

### class `PolygonPathCommand`

```java
public class PolygonPathCommand extends NPCWorldCommandBase /* */
```

#### Fields

- `float angle`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `int i`
- `ArrayDeque<RelativeWaypointDefinition> instructions`
- `double length`
- `OptionalArg<Double> lengthArg`  
  _final_
- `Vector3d position`
- `Integer sides`
- `RequiredArg<Integer> sidesArg`  
  _final_
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `for(int i = 0; i < sides.intValue()`
- **ctor** `get(context)`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `intValue()`
- **method** `public PolygonPathCommand()`
- **ctor** `super("polygon", "server.commands.npc.path.polygon.desc")`

