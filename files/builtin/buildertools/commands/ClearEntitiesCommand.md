# builtin/buildertools/commands/ClearEntitiesCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/ClearEntitiesCommand.java`

## Types

### class `ClearEntitiesCommand`

```java
public class ClearEntitiesCommand extends AbstractPlayerCommand
```

#### Fields

- `BuilderToolsPlugin.BuilderState builderState`
- `int depth`
- `ArrayList<Ref<EntityStore>> entitiesToRemove`
- `Store<EntityStore> entityStore`
- `int height`
- `Vector3i max`
- `Message MESSAGE_CLEARED`  
  _final_
- `Message MESSAGE_NO_SELECTION`  
  _final_
- `Vector3i min`
- `Player playerComponent`
- `BlockSelection selection`
- `int width`

#### Methods / Constructors

- **method** `public ClearEntitiesCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(Ref<EntityStore> entityRef : entitiesToRemove)`
- **ctor** `getSelection()`
- **ctor** `getSelectionMax()`
- **ctor** `getSelectionMin()`
- **ctor** `getState(playerComponent, playerRef)`
- **ctor** `getStore()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **ctor** `if(selection == null)`
- **ctor** `removeEntity(entityRef, RemoveReason.REMOVE)`
- **ctor** `requireNonNull(entitiesToRemove)`
- **ctor** `requirePermission("hytale.editor.selection.clipboard")`
- **ctor** `sendMessage(MESSAGE_NO_SELECTION)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("clearEntities", "server.commands.clearEntities.desc")`
- **ctor** `translation("server.commands.clearEntities.noSelection")`
- **ctor** `translation("server.commands.clearEntities.cleared")`

