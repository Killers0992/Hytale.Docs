# builtin/path/commands/PrefabPathEditCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/PrefabPathEditCommand.java`

## Types

### class `PrefabPathEditCommand`

```java
public class PrefabPathEditCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Entity entity`
- `Ref<EntityStore> entityRef`
- `Message MESSAGE_COMMANDS_NPC_PATH_EDIT_NO_ENTITY_IN_VIEW`  
  _final_
- `IPrefabPath path`
- `UUID pathId`
- `OptionalArg<UUID> pathIdArg`  
  _final_
- `PatrolPathMarkerEntity pathMarkerEntity`
- `Player playerComponent`
- `WorldPathData worldPathData`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getPathId()`
- **ctor** `getPrefabPath(0, pathId, false)`
- **ctor** `if(entity instanceof PatrolPathMarkerEntity)`
- **ctor** `if(path == null)`
- **method** `public PrefabPathEditCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_PATH_EDIT_NO_ENTITY_IN_VIEW)`
- **ctor** `setActivePrefabPath(pathId)`
- **ctor** `super("edit", "server.commands.npcpath.edit.desc")`
- **ctor** `translation("server.commands.npcpath.edit.noEntityInView")`

