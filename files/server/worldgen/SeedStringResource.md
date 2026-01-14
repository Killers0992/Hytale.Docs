# server/worldgen/SeedStringResource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/SeedStringResource.java`

## Types

### class `SeedStringResource`

```java
public class SeedStringResource implements SeedResource /* */
```

#### Fields

- `FileMaskCache<IIntCondition> biomeMaskRegistry`  
  _final_
- `BlockPlacementMaskRegistry blockMaskRegistry`  
  _final_
- `Path dataFolder`  
  _protected_
- `WorldGenPrefabLoader loader`  
  _protected_

#### Methods / Constructors

- **method** `new BlockPlacementMaskRegistry()`
- **method** `new FileMaskCache()`
- **method** `FileMaskCache<IIntCondition> getBiomeMaskRegistry()`  
  _public_
- **method** `BlockPlacementMaskRegistry getBlockMaskRegistry()`  
  _public_
- **method** `WorldGenPrefabLoader getLoader()`  
  _public_
- **method** `ResultBuffer.Bounds2d localBounds2d()`  
  _public_
- **method** `ResultBuffer.ResultBuffer2d localBuffer2d()`  
  _public_
- **method** `ResultBuffer.ResultBuffer3d localBuffer3d()`  
  _public_
- **ctor** `log("Set data-folder to: %s", dataFolder)`
- **ctor** `log(seedReport)`
- **method** `public SeedStringResource(@Nonnull PrefabStoreRoot prefabStore, @Nonnull Path dataFolder)`
- **method** `void setDataFolder(@Nonnull Path dataFolder)`  
  _public_
- **method** `void setPrefabStore(@Nonnull PrefabStoreRoot prefabStore)`  
  _public_
- **method** `new WorldGenPrefabLoader(prefabStore, dataFolder)`
- **method** `new WorldGenPrefabLoader(prefabStore, this.dataFolder)`
- **method** `void writeSeedReport(String seedReport)`  
  _public_

