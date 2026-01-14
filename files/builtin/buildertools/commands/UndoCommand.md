# builtin/buildertools/commands/UndoCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/UndoCommand.java`

## Types

### class `UndoCommand`

```java
public class UndoCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<Integer> countArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRefComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "u" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `executeUndo(store, ref, 1)`
- **method** `void executeUndo(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, int count)`  
  _static_
- **ctor** `requirePermission("hytale.editor.history")`
- **ctor** `requirePermission("hytale.editor.history")`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("undo", "server.commands.undo.desc")`
- **ctor** `super("server.commands.undo.desc")`
- **method** `public UndoCommand()`
- **method** `public UndoWithCountCommand()`

### class `UndoWithCountCommand`

```java
static class UndoWithCountCommand extends AbstractPlayerCommand /* */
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

