# builtin/buildertools/prefabeditor/commands/PrefabEditExitCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/commands/PrefabEditExitCommand.java`

## Types

### class `PrefabEditExitCommand`

```java
public class PrefabEditExitCommand extends AbstractAsyncPlayerCommand
```

#### Fields

- `List<PrefabEditingMetadata> dirtyPrefabs`
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_EDIT_NOT_EDITING_A_PREFAB`  
  _final_
- `Player playerComponent`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSessionManager prefabEditSessionManager`
- `CompletableFuture<Void> result`

#### Methods / Constructors

- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `if(prefabEditSession != null)`
- **method** `public PrefabEditExitCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_EDIT_NOT_EDITING_A_PREFAB)`
- **ctor** `super("exit", "server.commands.editprefab.exit.desc")`
- **ctor** `translation("server.commands.editprefab.exit.notEditingAPrefab")`

