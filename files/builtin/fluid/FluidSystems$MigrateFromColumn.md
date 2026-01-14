# builtin/fluid/FluidSystems$MigrateFromColumn.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/fluid/FluidSystems$MigrateFromColumn.java`

## Types

### class `MigrateFromColumn`

```java
public class MigrateFromColumn extends ChunkColumnMigrationSystem /* */
```

#### Fields

- `Holder[] arrayOfHolder`
- `BlockChunk blockChunkComponent`
- `ChunkColumn chunkColumnComponent`
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `FluidSection fluid`
- `int i`
- `BlockSection[] legacySections`
- `BlockSection paletteSection`
- `Query<ChunkStore> QUERY`  
  _final_
- `Holder<ChunkStore> section`

#### Methods / Constructors

- **ctor** `for(int i = 0; i < arrayOfHolder.length; i++)`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getMigratedSections()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getSectionHolders()`
- **ctor** `if(section != null && paletteSection != null)`
- **ctor** `if(fluid != null)`
- **ctor** `markNeedsSaving()`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `takeMigratedFluid()`

