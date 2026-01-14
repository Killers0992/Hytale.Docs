# server/core/universe/world/connectedblocks/CustomConnectedBlockTemplateAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/connectedblocks/CustomConnectedBlockTemplateAsset.java`

## Types

### class `CustomConnectedBlockTemplateAsset`

```java
public class CustomConnectedBlockTemplateAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, CustomConnectedBlockTemplateAsset>> /* */
```

#### Fields

- `CustomTemplateConnectedBlockPattern[] arrayOfCustomTemplateConnectedBlockPattern1`
- `CustomConnectedBlockTemplateAsset>> ASSET_STORE`
- `return ASSET_STORE`
- `byte b`
- `Optional<ConnectedBlocksUtil.ConnectedBlockResult> blockRotationIfMatchedOptional`
- `return blockRotationIfMatchedOptional`
- `CustomConnectedBlockTemplateAsset> CODEC`
- `CustomTemplateConnectedBlockPattern connectedBlockPattern`
- `ConnectedBlockShape connectedBlockShape`
- `ConnectedBlockShape> connectedBlockShapes`
- `boolean connectsToOtherMaterials`  
  _protected_
- `AssetExtraInfo.Data data`  
  _private_
- `BlockPattern.BlockEntry defaultBlock`
- `BlockPattern defaultShapeBlockPattern`
- `String defaultShapeName`  
  _private_
- `boolean dontUpdateAfterInitialPlacement`  
  _private_
- `int i`
- `< i`
- `String id`  
  _private_
- `CustomTemplateConnectedBlockPattern[] patterns`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `empty()`
- **ctor** `empty()`
- **ctor** `for(arrayOfCustomTemplateConnectedBlockPattern1 = patterns, i = arrayOfCustomTemplateConnectedBlockPattern1.length, b = 0; b < i;)`
- **ctor** `get(this.defaultShapeName)`
- **method** `CustomConnectedBlockTemplateAsset> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `CustomConnectedBlockTemplateAsset>> getAssetStore()`
- **ctor** `getAssetStore(CustomConnectedBlockTemplateAsset.class)`
- **method** `Optional<ConnectedBlocksUtil.ConnectedBlockResult> getConnectedBlockType(World world, Vector3i coordinate, CustomTemplateConnectedBlockRuleSet ruleSet, BlockType blockType, int rotation, Vector3i placementNormal, boolean useDefaultShapeIfNoMatch, boolean isPlacement)`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getPatternsToMatchAnyOf()`
- **ctor** `getValue()`
- **ctor** `if(useDefaultShapeIfNoMatch)`
- **ctor** `if(defaultShapeBlockPattern == null)`
- **method** `boolean isDontUpdateAfterInitialPlacement()`  
  _public_

