# builtin/buildertools/scriptedbrushes/operations/sequential/masks/AppendMaskFromToolArgOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/masks/AppendMaskFromToolArgOperation.java`

## Types

### class `AppendMaskFromToolArgOperation`

```java
public class AppendMaskFromToolArgOperation extends SequenceBrushOperation /* */
```

#### Fields

- `String additionalBlocksArg`  
  _public_
- `BuilderTool.ArgData argData`
- `String argNameArg`  
  _public_
- `Object argValue`
- `String blockName`
- `List<String> blockNames`
- `BlockPattern blockPattern`
- `BuilderTool builderTool`
- `BuilderCodec<AppendMaskFromToolArgOperation> CODEC`  
  _final_
- `BlockFilter filter`
- `BlockFilter.FilterType filterTypeArg`  
  _public_
- `boolean invertArg`  
  _public_
- `ItemStack itemStack`
- `BlockMask mask`
- `String patternStr`
- `int percentIdx`
- `Player playerComponent`
- `Object> toolArgs`
- `String trimmed`

#### Methods / Constructors

- **ctor** `add(blockName)`
- **ctor** `add(trimmed)`
- **method** `public AppendMaskFromToolArgOperation()`
- **ctor** `appendOperationMask(mask)`
- **method** `new BlockMask(new BlockFilter[] { filter })`
- **ctor** `build()`
- **ctor** `get(this.argNameArg)`
- **ctor** `getActiveBuilderTool(playerComponent)`
- **ctor** `getItemArgData(itemStack)`
- **ctor** `getItemInHand()`
- **ctor** `if(builderTool == null)`
- **ctor** `if(itemStack == null)`
- **ctor** `if(argValue instanceof BlockPattern)`
- **ctor** `indexOf('%')`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setErrorFlag("AppendMaskFromToolArg: No active builder tool")`
- **ctor** `setErrorFlag("AppendMaskFromToolArg: No item in hand")`
- **ctor** `setErrorFlag("AppendMaskFromToolArg: Tool arg '" + this.argNameArg + "' not found")`
- **ctor** `setErrorFlag("AppendMaskFromToolArg: No blocks to add to mask")`
- **ctor** `super("Append Mask From Tool Arg", "Append a mask from a Block tool arg with configurable filter type", false)`
- **ctor** `tool()`
- **ctor** `toString()`
- **ctor** `trim()`

