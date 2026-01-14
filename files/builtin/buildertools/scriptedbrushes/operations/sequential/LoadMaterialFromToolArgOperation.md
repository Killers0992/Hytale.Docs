# builtin/buildertools/scriptedbrushes/operations/sequential/LoadMaterialFromToolArgOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/LoadMaterialFromToolArgOperation.java`

## Types

### class `LoadMaterialFromToolArgOperation`

```java
public class LoadMaterialFromToolArgOperation extends SequenceBrushOperation /* */
```

#### Fields

- `BuilderTool.ArgData argData`
- `String argNameArg`  
  _public_
- `Object argValue`
- `BlockPattern blockPattern`
- `BuilderTool builderTool`
- `BuilderCodec<LoadMaterialFromToolArgOperation> CODEC`  
  _final_
- `ItemStack itemStack`
- `Player playerComponent`
- `Object> toolArgs`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get(this.argNameArg)`
- **ctor** `getActiveBuilderTool(playerComponent)`
- **ctor** `getItemArgData(itemStack)`
- **ctor** `getItemInHand()`
- **ctor** `if(builderTool == null)`
- **ctor** `if(itemStack == null)`
- **ctor** `if(argValue instanceof BlockPattern)`
- **method** `public LoadMaterialFromToolArgOperation()`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setErrorFlag("LoadMaterial: No active builder tool")`
- **ctor** `setErrorFlag("LoadMaterial: No item in hand")`
- **ctor** `setErrorFlag("LoadMaterial: Tool arg '" + this.argNameArg + "' not found")`
- **ctor** `setPattern(blockPattern)`
- **ctor** `super("Load Material", "Load material pattern from a Block tool arg", false)`
- **ctor** `tool()`

