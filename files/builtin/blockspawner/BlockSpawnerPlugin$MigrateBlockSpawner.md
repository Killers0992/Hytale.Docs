# builtin/blockspawner/BlockSpawnerPlugin$MigrateBlockSpawner.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blockspawner/BlockSpawnerPlugin$MigrateBlockSpawner.java`

## Types

### class `MigrateBlockSpawner`

```java
public class MigrateBlockSpawner extends BlockModule.MigrationSystem /* */
```

#### Fields

- `BlockSpawner blockSpawner`
- `UnknownComponents<ChunkStore> unknown`

#### Methods / Constructors

- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getUnknownComponentType()`
- **ctor** `if(blockSpawner != null)`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_

