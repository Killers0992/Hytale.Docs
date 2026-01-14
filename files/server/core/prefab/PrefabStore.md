# server/core/prefab/PrefabStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/prefab/PrefabStore.java`

## Types

### class `PrefabStore`

```java
public class PrefabStore
```

### class `AssetPackPrefabPath`

```java
final class AssetPackPrefabPath extends Record
```

#### Fields

- `return INSTANCE`
- `PluginManifest manifest`
- `AssetPack pack`  
  _final_
- `Path prefabsPath`  
  _final_

#### Methods / Constructors

- **method** `public AssetPackPrefabPath(@Nullable AssetPack pack, @Nonnull Path prefabsPath)`
- **method** `boolean equals(Object o)`  
  _final_
- **method** `PrefabStore get()`  
  _static_
- **method** `String getDisplayName()`  
  _public_
- **ctor** `getManifest()`
- **ctor** `getName()`
- **method** `String getPackName()`  
  _public_
- **method** `BlockSelection getWorldGenPrefab(@Nonnull String key)`  
  _public_
- **method** `BlockSelection getWorldGenPrefab(@Nonnull Path prefabsPath, @Nonnull String key)`  
  _public_
- **method** `BlockSelection> getWorldGenPrefabDir(@Nonnull String key)`
- **method** `int hashCode()`  
  _final_
- **method** `boolean isBasePack()`  
  _public_
- **method** `boolean isFromAssetPack()`  
  _public_
- **method** `AssetPack pack()`  
  _public_
- **method** `Path prefabsPath()`  
  _public_
- **ctor** `return(this.pack != null)`
- **method** `void saveWorldGenPrefab(@Nonnull String key, @Nonnull BlockSelection prefab)`  
  _public_
- **ctor** `saveWorldGenPrefab(key, prefab, false)`
- **method** `String toString()`  
  _final_

