# server/core/universe/world/connectedblocks/CustomTemplateConnectedBlockRuleSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/connectedblocks/CustomTemplateConnectedBlockRuleSet.java`

## Types

### class `CustomTemplateConnectedBlockRuleSet`

```java
public class CustomTemplateConnectedBlockRuleSet extends ConnectedBlockRuleSet /* */
```

#### Fields

- `Integer[] arrayOfInteger`
- `byte b`
- `BlockPattern blockPattern`
- `BuilderCodec<CustomTemplateConnectedBlockRuleSet> CODEC`  
  _final_
- `int i`
- `< i`
- `String name`
- `int resolvedKey`
- `String shapeAssetId`  
  _private_
- `BlockPattern> shapeNameToBlockPatternMap`
- `Set<String> shapes`
- `Int2ObjectMap<Set<String>> shapesPerBlockType`  
  _final_
- `CustomConnectedBlockTemplateAsset shapeTemplateAsset`
- `CustomConnectedBlockTemplateAsset templateAsset`

#### Methods / Constructors

- **ctor** `add(name)`
- **ctor** `build()`
- **ctor** `empty()`
- **ctor** `getAsset(this.shapeAssetId)`
- **method** `Optional<ConnectedBlocksUtil.ConnectedBlockResult> getConnectedBlockType(World world, Vector3i testedCoordinate, BlockType blockType, int rotation, Vector3i placementNormal, boolean isPlacement)`  
  _public_
- **ctor** `getConnectedBlockType(world, testedCoordinate, this, blockType, rotation, placementNormal, true, isPlacement)`
- **ctor** `getKey()`
- **method** `BlockPattern> getShapeNameToBlockPatternMap()`
- **method** `Set<String> getShapesForBlockType(int blockTypeKey)`  
  _public_
- **method** `CustomConnectedBlockTemplateAsset getShapeTemplateAsset()`  
  _public_
- **ctor** `getShapeTemplateAsset()`
- **ctor** `getShapeTemplateAsset()`
- **ctor** `getValue()`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `intValue()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `boolean onlyUpdateOnPlacement()`  
  _public_
- **method** `void updateCachedBlockTypes(BlockType blockType, BlockTypeAssetMap<String, BlockType> assetMap)`  
  _public_
- **ctor** `updateCachedBlockTypes(blockType, assetMap)`

