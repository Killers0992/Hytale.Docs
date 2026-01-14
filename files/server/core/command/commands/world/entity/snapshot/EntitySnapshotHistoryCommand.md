# server/core/command/commands/world/entity/snapshot/EntitySnapshotHistoryCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/snapshot/EntitySnapshotHistoryCommand.java`

## Types

### class `EntitySnapshotHistoryCommand`

```java
public class EntitySnapshotHistoryCommand extends AbstractWorldCommand
```

#### Fields

- `int i`
- `int idx`
- `EntityStore> playerSpatialResource`
- `Vector3d pos`
- `ObjectList<Ref<EntityStore>> results`
- `EntitySnapshot snapshot`
- `SnapshotBuffer snapshotBufferComponent`
- `SnapshotBuffer> snapshotBufferComponentType`

#### Methods / Constructors

- **method** `public EntitySnapshotHistoryCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int idx = 0; idx < chunk.size()`
- **ctor** `for(int i = snapshotBufferComponent.getOldestTickIndex()`
- **ctor** `getComponent(idx, snapshotBufferComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getCurrentTickIndex()`
- **ctor** `getPosition()`
- **ctor** `getSnapshot(i)`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `super("history", "server.commands.entity.snapshot.history.desc")`

