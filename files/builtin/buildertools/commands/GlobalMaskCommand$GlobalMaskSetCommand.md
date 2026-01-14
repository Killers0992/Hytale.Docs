# builtin/buildertools/commands/GlobalMaskCommand$GlobalMaskSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/GlobalMaskCommand$GlobalMaskSetCommand.java`

## Types

### class `GlobalMaskSetCommand`

```java
class GlobalMaskSetCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `BlockMask mask`
- `RequiredArg<BlockMask> maskArg`  
  _final_
- `Player playerComponent`

#### Methods / Constructors

- **ctor** `catch(IllegalArgumentException e)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **method** `public GlobalMaskSetCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("server.commands.globalmask.desc")`
- **ctor** `withRequiredArg("mask", "server.commands.globalmask.mask.desc", ArgTypes.BLOCK_MASK)`

