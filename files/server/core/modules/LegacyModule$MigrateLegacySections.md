# server/core/modules/LegacyModule$MigrateLegacySections.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/LegacyModule$MigrateLegacySections.java`

## Types

### class `MigrateLegacySections`

```java
public class MigrateLegacySections extends ChunkColumnMigrationSystem /* */
```

#### Fields

- `Holder[] arrayOfHolder`
- `BlockChunk blockChunk`
- `BlockSection blockSection`
- `ChunkColumn column`
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `int i`
- `BlockSection[] migratedSections`
- `Query<ChunkStore> QUERY`  
  _final_
- `Holder<ChunkStore> section`

#### Methods / Constructors

- **ctor** `for(int i = 0; i < arrayOfHolder.length; i++)`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getSectionHolders()`
- **ctor** `if(migratedSections != null)`
- **ctor** `if(section != null && blockSection != null)`
- **ctor** `markNeedsSaving()`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `takeMigratedSections()`

