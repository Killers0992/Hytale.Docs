# server/core/universe/world/chunk/systems/ChunkSystems$EnsureBlockSection.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/systems/ChunkSystems$EnsureBlockSection.java`

## Types

### class `EnsureBlockSection`

```java
public class EnsureBlockSection extends HolderSystem<ChunkStore> /* */
```

#### Fields

- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **ctor** `firstSet()`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_

