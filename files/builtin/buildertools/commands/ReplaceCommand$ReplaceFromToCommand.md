# builtin/buildertools/commands/ReplaceCommand$ReplaceFromToCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/ReplaceCommand$ReplaceFromToCommand.java`

## Types

### class `ReplaceFromToCommand`

```java
class ReplaceFromToCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<String> fromArg`  
  _final_
- `FlagArg regexFlag`  
  _final_
- `FlagArg substringSwapFlag`  
  _final_
- `RequiredArg<BlockPattern> toArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public ReplaceFromToCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("server.commands.replace.desc")`
- **ctor** `withFlagArg("substringSwap", "server.commands.replace.substringSwap.desc")`
- **ctor** `withFlagArg("regex", "server.commands.replace.regex.desc")`
- **ctor** `withRequiredArg("to", "server.commands.replace.toBlock.desc", ArgTypes.BLOCK_PATTERN)`

