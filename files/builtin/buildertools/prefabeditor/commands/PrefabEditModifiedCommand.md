# builtin/buildertools/prefabeditor/commands/PrefabEditModifiedCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/commands/PrefabEditModifiedCommand.java`

## Types

### class `PrefabEditModifiedCommand`

```java
public class PrefabEditModifiedCommand extends AbstractPlayerCommand
```

#### Fields

- `Collection<PrefabEditingMetadata> loadedPrefabs`
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION`  
  _final_
- `List<PrefabEditingMetadata> modifiedPrefabs`
- `UUID playerUUID`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSessionManager prefabEditSessionManager`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPrefabEditSession(playerUUID)`
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `getUuid()`
- **ctor** `if(prefabEditSession == null)`
- **method** `public PrefabEditModifiedCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION)`
- **ctor** `super("modified", "server.commands.editprefab.modified.desc")`
- **ctor** `translation("server.commands.editprefab.notInEditSession")`
- **ctor** `values()`

