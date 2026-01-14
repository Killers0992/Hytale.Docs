# builtin/buildertools/prefabeditor/commands/PrefabEditInfoCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/commands/PrefabEditInfoCommand.java`

## Types

### class `PrefabEditInfoCommand`

```java
public class PrefabEditInfoCommand extends AbstractPlayerCommand
```

#### Fields

- `Vector3i maxPoint`
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_NO_PREFAB_SELECTED`  
  _final_
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION`  
  _final_
- `Vector3i minPoint`
- `UUID playerUUID`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSessionManager prefabEditSessionManager`
- `PrefabEditingMetadata selectedPrefab`
- `UUIDComponent uuidComponent`
- `int xWidth`
- `int yHeight`
- `int zWidth`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getMaxPoint()`
- **ctor** `getMinPoint()`
- **ctor** `getPrefabEditSession(playerUUID)`
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `getSelectedPrefab(playerUUID)`
- **ctor** `getUuid()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **ctor** `if(prefabEditSession == null)`
- **ctor** `if(selectedPrefab == null)`
- **method** `public PrefabEditInfoCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_NO_PREFAB_SELECTED)`
- **ctor** `super("info", "server.commands.editprefab.info.desc")`
- **ctor** `translation("server.commands.editprefab.notInEditSession")`
- **ctor** `translation("server.commands.editprefab.noPrefabSelected")`

