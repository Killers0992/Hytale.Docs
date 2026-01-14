# server/core/asset/type/blocktype/config/farming/GrowthModifierAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/farming/GrowthModifierAsset.java`

## Types

### class `GrowthModifierAsset`

```java
abstract class GrowthModifierAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, GrowthModifierAsset>>
```

#### Fields

- `BuilderCodec<GrowthModifierAsset> ABSTRACT_CODEC`  
  _final_
- `GrowthModifierAsset>> ASSET_STORE`
- `return ASSET_STORE`
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `GrowthModifierAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _protected_
- `double modifier`  
  _protected_

#### Methods / Constructors

- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `GrowthModifierAsset> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `GrowthModifierAsset>> getAssetStore()`
- **ctor** `getAssetStore(GrowthModifierAsset.class)`
- **method** `double getCurrentGrowthMultiplier(CommandBuffer<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z, boolean initialTick)`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `double getModifier()`  
  _public_
- **method** `public GrowthModifierAsset()`
- **method** `public GrowthModifierAsset(String id)`
- **method** `String toString()`  
  _public_

