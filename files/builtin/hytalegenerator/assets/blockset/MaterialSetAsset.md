# builtin/hytalegenerator/assets/blockset/MaterialSetAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/blockset/MaterialSetAsset.java`

## Types

### class `MaterialSetAsset`

```java
public class MaterialSetAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, MaterialSetAsset>>, Cleanable /* */
```

#### Fields

- `MaterialSetAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `boolean inclusive`  
  _private_
- `MaterialAsset[] materialAssets`  
  _private_
- `ArrayList<Material> materials`

#### Methods / Constructors

- **ctor** `build()`
- **method** `MaterialSet build(@Nonnull MaterialCache materialCache)`  
  _public_
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `for(MaterialAsset materialAsset : this.materialAssets)`
- **method** `String getId()`  
  _public_
- **ctor** `if(materialAsset != null)`
- **method** `new MaterialSet(this.inclusive, materials)`

