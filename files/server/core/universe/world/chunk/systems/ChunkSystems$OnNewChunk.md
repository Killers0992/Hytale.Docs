# server/core/universe/world/chunk/systems/ChunkSystems$OnNewChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/systems/ChunkSystems$OnNewChunk.java`

## Types

### class `OnNewChunk`

```java
public class OnNewChunk extends ChunkColumnMigrationSystem /* */
```

#### Fields

- `int i`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `Holder[] sectionHolders`

#### Methods / Constructors

- **ctor** `firstSet()`
- **ctor** `for(int i = 0; i < sectionHolders.length; i++)`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `newHolder()`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_

