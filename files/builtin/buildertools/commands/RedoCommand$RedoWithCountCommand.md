# builtin/buildertools/commands/RedoCommand$RedoWithCountCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/RedoCommand$RedoWithCountCommand.java`

## Types

### class `RedoWithCountCommand`

```java
class RedoWithCountCommand extends AbstractPlayerCommand /* */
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

