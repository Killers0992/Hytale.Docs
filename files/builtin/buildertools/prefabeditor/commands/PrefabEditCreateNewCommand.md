# builtin/buildertools/prefabeditor/commands/PrefabEditCreateNewCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/commands/PrefabEditCreateNewCommand.java`

## Types

### class `PrefabEditCreateNewCommand`

```java
public class PrefabEditCreateNewCommand extends AbstractAsyncPlayerCommand /* */
```

#### Fields

- `DefaultArg<Integer> flatNumBlocksBelowArg`  
  _final_
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_NEW_ERRORS_NOT_A_FILE`  
  _final_
- `Player playerComponent`
- `Path prefabBaseDirectory`
- `PrefabEditorCreationSettings prefabEditorLoadCommandSettings`
- `String prefabName`
- `RequiredArg<String> prefabNameArg`  
  _final_
- `Path prefabPath`
- `DefaultArg<PrefabRootDirectory> prefabPathArg`  
  _final_
- `DefaultArg<WorldGenType> worldGenTypeArg`  
  _final_

#### Methods / Constructors

- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getPrefabPath()`
- **method** `public PrefabEditCreateNewCommand()`
- **ctor** `resolve(prefabName)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_NEW_ERRORS_NOT_A_FILE)`
- **ctor** `super("new", "server.commands.editprefab.new.desc")`
- **ctor** `translation("server.commands.editprefab.new.errors.notAFile")`

