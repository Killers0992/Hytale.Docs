# builtin/buildertools/prefabeditor/commands/PrefabEditSaveUICommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/commands/PrefabEditSaveUICommand.java`

## Types

### class `PrefabEditSaveUICommand`

```java
public class PrefabEditSaveUICommand extends AbstractPlayerCommand
```

#### Fields

- `Message MESSAGE_COMMANDS_EDIT_PREFAB_NO_PREFABS_LOADED`  
  _final_
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION`  
  _final_
- `Player playerComponent`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSessionManager prefabEditSessionManager`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `if(prefabEditSession == null)`
- **method** `public PrefabEditSaveUICommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_NO_PREFABS_LOADED)`
- **ctor** `super("saveui", "server.commands.editprefab.saveui.desc")`
- **ctor** `translation("server.commands.editprefab.notInEditSession")`
- **ctor** `translation("server.commands.editprefab.save.noPrefabsLoaded")`

