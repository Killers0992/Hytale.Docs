# builtin/buildertools/prefabeditor/commands/PrefabEditKillEntitiesCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/commands/PrefabEditKillEntitiesCommand.java`

## Types

### class `PrefabEditKillEntitiesCommand`

```java
public class PrefabEditKillEntitiesCommand extends AbstractPlayerCommand
```

#### Fields

- `List<Ref<EntityStore>> entitiesInBox`
- `Vector3i lengths`
- `Vector3d max`
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_NO_PREFAB_SELECTED`  
  _final_
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION`  
  _final_
- `Vector3d min`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSessionManager prefabEditSessionManager`
- `PrefabEditingMetadata selectedPrefab`
- `Vector3i selectionMax`
- `Vector3i selectionMin`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(Ref<EntityStore> entityRef : entitiesInBox)`
- **ctor** `getMaxPoint()`
- **ctor** `getMinPoint()`
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `if(prefabEditSession == null)`
- **ctor** `if(selectedPrefab == null)`
- **method** `public PrefabEditKillEntitiesCommand()`
- **ctor** `removeEntity(entityRef, RemoveReason.REMOVE)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_NO_PREFAB_SELECTED)`
- **ctor** `subtract(selectionMin)`
- **ctor** `super("kill", "server.commands.editprefab.kill.desc")`
- **ctor** `translation("servers.commands.editprefab.notInEditSession")`
- **ctor** `translation("server.commands.editprefab.noPrefabSelected")`
- **method** `new Vector3d(selectionMin.x, selectionMin.y, selectionMin.z)`

