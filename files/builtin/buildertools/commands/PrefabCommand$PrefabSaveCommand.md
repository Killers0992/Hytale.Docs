# builtin/buildertools/commands/PrefabCommand$PrefabSaveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/PrefabCommand$PrefabSaveCommand.java`

## Types

### class `PrefabSaveCommand`

```java
class PrefabSaveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `BuilderToolsPlugin.BuilderState builderState`
- `Player playerComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getState(playerComponent, playerRef)`
- **method** `public PrefabSaveCommand()`
- **ctor** `requirePermission("hytale.editor.prefab.manage")`
- **ctor** `super("save", "server.commands.prefab.save.desc")`

