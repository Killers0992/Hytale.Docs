# builtin/buildertools/commands/UndoCommand$UndoWithCountCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/UndoCommand$UndoWithCountCommand.java`

## Types

### class `UndoWithCountCommand`

```java
class UndoWithCountCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<Integer> countArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `requirePermission("hytale.editor.history")`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("server.commands.undo.desc")`
- **method** `public UndoWithCountCommand()`

