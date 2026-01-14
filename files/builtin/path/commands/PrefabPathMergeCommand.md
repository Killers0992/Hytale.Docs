# builtin/path/commands/PrefabPathMergeCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/PrefabPathMergeCommand.java`

## Types

### class `PrefabPathMergeCommand`

```java
public class PrefabPathMergeCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `IPrefabPath activePath`
- `UUID activePathId`
- `Message MESSAGE_COMMANDS_NPC_PATH_MERGE_NO_ACTIVE_PATH`  
  _final_
- `Player playerComponent`
- `IPrefabPath targetPath`
- `UUID targetPathId`
- `RequiredArg<UUID> targetPathIdArg`  
  _final_
- `WorldPathData worldPathData`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_NPC_PATH_MERGE_NO_ACTIVE_PATH)`
- **ctor** `get(context)`
- **ctor** `getActivePrefabPath()`
- **ctor** `getPrefabPath(0, activePathId, false)`
- **ctor** `getPrefabPath(0, targetPathId, false)`
- **ctor** `if(activePathId == null)`
- **method** `public PrefabPathMergeCommand()`
- **ctor** `removePrefabPath(0, targetPathId)`
- **ctor** `super("merge", "server.commands.npcpath.merge.desc")`
- **ctor** `translation("server.commands.npcpath.merge.noActivePath")`

