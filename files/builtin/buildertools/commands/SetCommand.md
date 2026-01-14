# builtin/buildertools/commands/SetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/SetCommand.java`

## Types

### class `SetCommand`

```java
public class SetCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `BlockPattern pattern`
- `RequiredArg<BlockPattern> patternArg`  
  _final_
- `Player playerComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "set" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `requirePermission("hytale.editor.selection.modify")`
- **method** `public SetCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("setBlocks", "server.commands.set.desc")`
- **ctor** `withRequiredArg("pattern", "server.commands.set.args.blocktype.desc", ArgTypes.BLOCK_PATTERN)`

