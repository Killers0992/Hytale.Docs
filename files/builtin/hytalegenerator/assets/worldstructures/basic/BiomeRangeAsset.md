# builtin/hytalegenerator/assets/worldstructures/basic/BiomeRangeAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/worldstructures/basic/BiomeRangeAsset.java`

## Types

### class `BiomeRangeAsset`

```java
public class BiomeRangeAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, BiomeRangeAsset>> /* */
```

#### Fields

- `String biomeAssetId`  
  _private_
- `BiomeRangeAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `double max`  
  _private_
- `double min`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getAsset(this.biomeAssetId)`
- **method** `BiomeAsset getBiomeAsset()`  
  _public_
- **method** `String getBiomeAssetId()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `DoubleRange getRange()`  
  _public_
- **ctor** `inclusive(this.min, this.max)`

