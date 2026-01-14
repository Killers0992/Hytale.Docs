# server/core/asset/type/blocktype/config/BlockMigration.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/BlockMigration.java`

## Types

### class `BlockMigration`

```java
public class BlockMigration implements JsonAssetWithMap<Integer, DefaultAssetMap<Integer, BlockMigration>> /* */
```

#### Fields

- `BlockMigration> ASSET_MAP`
- `return ASSET_MAP`
- `return blockTypeKey`
- `BlockMigration> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String direct`
- `return direct`
- `String> directMigrations`
- `int id`  
  _protected_
- `String name`
- `return name`
- `String> nameMigrations`

#### Methods / Constructors

- **method** `public BlockMigration(int id, Map<String, String> directMigrations, Map<String, String> nameMigrations)`
- **method** `protected BlockMigration()`
- **ctor** `build()`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **ctor** `get(blockTypeKey)`
- **ctor** `get(blockTypeKey)`
- **method** `BlockMigration> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `String getDirectMigration(String blockTypeKey)`  
  _public_
- **method** `String> getDirectMigrations()`
- **method** `Integer getId()`  
  _public_
- **method** `String getMigration(@Nonnull String blockTypeKey)`  
  _public_
- **method** `String getNameMigration(@Nonnull String blockTypeKey)`  
  _public_
- **method** `String> getNameMigrations()`
- **ctor** `getOrDefault(blockTypeKey, blockTypeKey)`
- **ctor** `getOrDefault(blockTypeKey, blockTypeKey)`
- **method** `String toString()`  
  _public_
- **ctor** `valueOf(this.id)`

