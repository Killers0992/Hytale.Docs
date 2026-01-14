# builtin/path/commands/PrefabPathNodesCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/PrefabPathNodesCommand.java`

## Types

### class `PrefabPathNodesCommand`

```java
public class PrefabPathNodesCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Message msg`
- `int[] order`
- `IPrefabPath path`
- `RequiredArg<UUID> pathArg`  
  _final_
- `Vector3d pos`
- `Vector3f rotation`
- `StringBuilder sb`
- `UUID uuid`
- `List<IPrefabPathWaypoint> waypoints`
- `Integer worldgenId`
- `RequiredArg<Integer> worldgenIdArg`  
  _final_
- `WorldPathData worldPathData`

#### Methods / Constructors

- **ctor** `append(" ]:")`
- **ctor** `append("\n Waypoints: ")`
- **ctor** `append('s')`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `forEach(waypoint -> { /* */ if (waypoint == null)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getPathWaypoints()`
- **ctor** `if(path == null)`
- **method** `public PrefabPathNodesCommand()`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Path [ ")`
- **ctor** `super("nodes", "server.commands.npcpath.nodes.desc")`

