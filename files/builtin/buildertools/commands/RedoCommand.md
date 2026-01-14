# builtin/buildertools/commands/RedoCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/RedoCommand.java`

## Types

### class `RedoCommand`

```java
public class RedoCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<Integer> countArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRefComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "r" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `executeRedo(store, ref, 1)`
- **method** `void executeRedo(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, int count)`  
  _static_
- **method** `public RedoCommand()`
- **method** `public RedoWithCountCommand()`
- **ctor** `requirePermission("hytale.editor.history")`
- **ctor** `requirePermission("hytale.editor.history")`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("redo", "server.commands.redo.desc")`
- **ctor** `super("server.commands.redo.desc")`

### class `RedoWithCountCommand`

```java
static class RedoWithCountCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<Integer> countArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public RedoWithCountCommand()`
- **ctor** `requirePermission("hytale.editor.history")`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("server.commands.redo.desc")`

