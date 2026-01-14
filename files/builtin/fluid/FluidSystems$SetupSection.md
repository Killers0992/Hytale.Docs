# builtin/fluid/FluidSystems$SetupSection.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/fluid/FluidSystems$SetupSection.java`

## Types

### class `SetupSection`

```java
public class SetupSection extends HolderSystem<ChunkStore> /* */
```

#### Fields

- `ChunkSection chunkSectionComponent`
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `FluidSection fluidSectionComponent`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_

