# builtin/buildertools/commands/ReplaceCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/ReplaceCommand.java`

## Types

### class `ReplaceCommand`

```java
public class ReplaceCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `int[] arrayOfInt`
- `int[] arrayOfInt`
- `BlockType> assetMap`
- `int blockId`
- `String[] blockKeys`
- `String blockKeyStr`
- `BlockType blockType`
- `RequiredArg<String> fromArg`  
  _final_
- `int fromBlockId`
- `Material fromMaterial`
- `int i`
- `int index`
- `Pattern pattern`
- `Player playerComponent`
- `FlagArg regexFlag`  
  _final_
- `FlagArg regexFlag`  
  _final_
- `String replacedKey`
- `int[] result`
- `return result`
- `FlagArg substringSwapFlag`  
  _final_
- `FlagArg substringSwapFlag`  
  _final_
- `Int2IntArrayMap swapMap`
- `RequiredArg<BlockPattern> toArg`  
  _final_
- `RequiredArg<BlockPattern> toArg`  
  _final_
- `Integer[] toBlockIds`
- `int[] toIds`
- `Material toMaterial`
- `String toValue`

#### Methods / Constructors

- **ctor** `catch(Exception e)`
- **ctor** `catch(PatternSyntaxException e)`
- **ctor** `compile(fromValue)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeReplace(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nullable String fromValue, @Nonnull BlockPattern toPattern, boolean substringSwap, boolean regex)`  
  _static_
- **ctor** `for(int blockId = 0; blockId < assetMap.getAssetCount()`
- **ctor** `for(String from : blockKeys)`
- **ctor** `for(int i = 0; i < arr.length; i++)`
- **ctor** `fromKey(toValue)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAssetMap()`
- **ctor** `getBlockId()`
- **ctor** `getId()`
- **ctor** `getIndex(replacedKey)`
- **ctor** `getResolvedKeys()`
- **ctor** `if(toMaterial == null)`
- **ctor** `if(fromValue == null && !substringSwap && !regex)`
- **ctor** `if(fromValue == null)`
- **ctor** `if(fromMaterial == null)`
- **ctor** `if(substringSwap)`
- **ctor** `if(index != Integer.MIN_VALUE)`
- **ctor** `if(regex)`
- **method** `new Int2IntArrayMap()`
- **ctor** `intValue()`
- **ctor** `put(blockId, index)`
- **method** `public ReplaceCommand()`
- **method** `public ReplaceFromToCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `split(",")`
- **ctor** `super("replace", "server.commands.replace.desc")`
- **ctor** `super("server.commands.replace.desc")`
- **ctor** `toIntArray(toBlockIds)`
- **ctor** `toIntArray(toBlockIds)`
- **ctor** `toIntArray(toBlockIds)`
- **method** `int[] toIntArray(Integer[] arr)`  
  _static_
- **ctor** `toString()`
- **ctor** `withFlagArg("substringSwap", "server.commands.replace.substringSwap.desc")`
- **ctor** `withFlagArg("regex", "server.commands.replace.regex.desc")`
- **ctor** `withFlagArg("substringSwap", "server.commands.replace.substringSwap.desc")`
- **ctor** `withFlagArg("regex", "server.commands.replace.regex.desc")`
- **ctor** `withRequiredArg("to", "server.commands.replace.toBlock.desc", ArgTypes.BLOCK_PATTERN)`
- **ctor** `withRequiredArg("to", "server.commands.replace.toBlock.desc", ArgTypes.BLOCK_PATTERN)`

### class `ReplaceFromToCommand`

```java
static class ReplaceFromToCommand extends AbstractPlayerCommand /* */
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

