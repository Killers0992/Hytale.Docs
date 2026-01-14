# server/core/asset/type/buildertool/config/BuilderTool.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/buildertool/config/BuilderTool.java`

## Types

### class `BuilderTool`

```java
public class BuilderTool implements JsonAssetWithMap<String, DefaultAssetMap<String, BuilderTool>>, NetworkSerializable<BuilderToolState>
```

#### Fields

- `ItemStack activeItemStack`
- `ToolArg arg`
- `ArgData argData`
- `return argData`
- `return argData`
- `ToolArg> args`
- `ToolArg> argsCodec`
- `BuilderTool> ASSET_MAP`
- `return ASSET_MAP`
- `BrushData.Values brush`  
  _final_
- `KeyedCodec<BrushData.Values> BRUSH_DATA_KEY_CODEC`  
  _final_
- `BrushData.Values brushArgs`
- `String brushConfigurationCommand`  
  _protected_
- `BrushData brushData`  
  _protected_
- `BrushData.Values brushData`
- `BuilderTool builderToolAsset`
- `BuilderTool builderToolAsset`
- `BuilderToolData builderToolData`
- `BuilderToolState cached`
- `return cached`
- `SoftReference<BuilderToolState> cachedPacket`  
  _private_
- `BuilderTool> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `BuilderTool DEFAULT`  
  _final_
- `Object> defaultToolArgs`
- `String id`  
  _protected_
- `boolean isBrush`  
  _protected_
- `Item item`
- `BsonDocument meta`
- `Object> newToolArgs`
- `Object> newToolArgs`
- `Object newValue`
- `return null`
- `return null`
- `Object> object2ObjectOpenHashMap`
- `BuilderToolArg> object2ObjectOpenHashMap`
- `BuilderToolState packet`
- `return packet`
- `Object> tool`
- `Object> tool`
- `Object> tool`
- `String TOOL_DATA_KEY`  
  _final_
- `Object> toolArgs`
- `Object> toolData`

#### Methods / Constructors

- **method** `new ArgData(toolArgs, brushArgs)`
- **method** `public ArgData(Map<String, Object> tool, BrushData.Values brush)`
- **method** `BrushData.Values brush()`  
  _public_
- **method** `new BsonDocument()`
- **ctor** `build()`
- **method** `new BuilderTool()`
- **method** `new BuilderToolState()`
- **method** `ItemStack createItemStack(@Nonnull String itemId, int quantity, @Nonnull ArgData argData)`  
  _public_
- **ctor** `emptyMap()`
- **method** `boolean equals(Object o)`  
  _final_
- **ctor** `fromString(value)`
- **ctor** `get(id)`
- **ctor** `get()`
- **method** `BuilderTool getActiveBuilderTool(@Nonnull Player player)`  
  _static_
- **method** `ToolArg> getArgs()`
- **method** `ToolArg> getArgsCodec()`
- **method** `BuilderTool> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `String getBrushConfigurationCommand()`  
  _public_
- **method** `BrushData getBrushData()`  
  _public_
- **ctor** `getBuilderToolData()`
- **method** `BrushData.Values getDefaultBrushArgs(@Nonnull ItemStack itemStack)`  
  _private_
- **method** `Object> getDefaultToolArgs(@Nonnull ItemStack itemStack)`
- **ctor** `getFromMetadataOrNull(BRUSH_DATA_KEY_CODEC)`
- **method** `String getId()`  
  _public_
- **ctor** `getItem()`
- **method** `ArgData getItemArgData(@Nonnull ItemStack itemStack)`  
  _public_
- **ctor** `getItemArgData(itemStack)`
- **ctor** `getItemInHand()`
- **method** `int hashCode()`  
  _final_
- **ctor** `if(this.isBrush)`
- **ctor** `if(group == BuilderToolArgGroup.Brush)`
- **ctor** `if(value == null)`
- **method** `boolean isBrush()`  
  _public_
- **method** `new ItemStack(itemId, quantity, meta)`
- **method** `new KeyedCodec("BrushData", BrushData.Values.CODEC)`
- **method** `new MapProvidedMapCodec(builderTool.args, ToolArg::getCodec, java.util.HashMap::new)`
- **method** `new Object2ObjectOpenHashMap(tool)`
- **method** `new Object2ObjectOpenHashMap(tool)`
- **ctor** `put(meta, argData.brush)`
- **ctor** `put(argId, value)`
- **ctor** `remove(argId)`
- **ctor** `removeToolArg(argData, id)`
- **method** `ArgData removeToolArg(@Nonnull ArgData argData, String argId)`  
  _static_
- **ctor** `setToolArg(argData, id, newValue)`
- **method** `ArgData setToolArg(@Nonnull ArgData argData, String argId, Object value)`  
  _static_
- **method** `Object> tool()`
- **ctor** `tool()`
- **ctor** `tool()`
- **method** `BuilderToolState toPacket()`  
  _public_
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `ItemStack updateArgMetadata(@Nonnull ItemStack itemStack, BuilderToolArgGroup group, @Nonnull String id, @Nullable String value)`  
  _public_
- **ctor** `updateArgValue(argData.brush, id, value)`
- **ctor** `Values(builderToolAsset.brushData)`

### class `ArgData`

```java
final class ArgData extends Record
```

#### Fields

- `return argData`
- `return argData`
- `BrushData.Values brush`  
  _final_
- `Object> newToolArgs`
- `Object> newToolArgs`
- `Object> tool`
- `Object> tool`
- `Object> tool`

#### Methods / Constructors

- **method** `public ArgData(Map<String, Object> tool, BrushData.Values brush)`
- **method** `BrushData.Values brush()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `new Object2ObjectOpenHashMap(tool)`
- **method** `new Object2ObjectOpenHashMap(tool)`
- **ctor** `put(argId, value)`
- **ctor** `remove(argId)`
- **method** `ArgData removeToolArg(@Nonnull ArgData argData, String argId)`  
  _static_
- **method** `ArgData setToolArg(@Nonnull ArgData argData, String argId, Object value)`  
  _static_
- **method** `Object> tool()`
- **ctor** `tool()`
- **ctor** `tool()`
- **method** `String toString()`  
  _public_

