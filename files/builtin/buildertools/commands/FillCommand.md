# builtin/buildertools/commands/FillCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/FillCommand.java`

## Types

### class `FillCommand`

```java
public class FillCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `BlockPattern pattern`
- `RequiredArg<BlockPattern> patternArg`  
  _final_
- `Player playerComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "fill" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public FillCommand()`
- **ctor** `get(context)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("fillBlocks", "server.commands.fill.desc")`
- **ctor** `withRequiredArg("pattern", "server.commands.fill.args.replacement.desc", ArgTypes.BLOCK_PATTERN)`

