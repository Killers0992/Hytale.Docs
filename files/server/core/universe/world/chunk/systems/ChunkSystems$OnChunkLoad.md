# server/core/universe/world/chunk/systems/ChunkSystems$OnChunkLoad.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/systems/ChunkSystems$OnChunkLoad.java`

## Types

### class `OnChunkLoad`

```java
public class OnChunkLoad extends RefSystem<ChunkStore> /* */
```

#### Fields

- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `Ref[] arrayOfRef`
- `Ref[] arrayOfRef`
- `ChunkColumn chunk`
- `ChunkColumn chunk`
- `Set<Dependency<ChunkStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `int i`
- `int i`
- `boolean isNonTicking`
- `int j`
- `Holder<ChunkStore> newSection`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `ChunkSection section`
- `Ref<ChunkStore> section`
- `WorldChunk worldChunk`

#### Methods / Constructors

- **ctor** `addEntities(arrayOfHolder, 0, arrayOfRef, 0, arrayOfRef.length, AddReason.LOAD)`
- **ctor** `addEntity(newSection, AddReason.SPAWN)`
- **ctor** `for(int j = 0; j < arrayOfHolder.length; j++)`
- **ctor** `for(int i = 0; i < arrayOfRef.length; i++)`
- **ctor** `for(int i = 0; i < arrayOfRef.length; i++)`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getSections()`
- **ctor** `getSections()`
- **ctor** `if(arrayOfHolder != null && arrayOfHolder.length > 0 && arrayOfHolder[0] != null)`
- **ctor** `if(isNonTicking)`
- **ctor** `if(section == null)`
- **ctor** `if(arrayOfRef[i] == null)`
- **ctor** `if(isNonTicking)`
- **ctor** `newHolder()`
- **ctor** `newHolder()`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `putSectionHolders(arrayOfHolder)`
- **ctor** `removeEntity(section, arrayOfHolder[i], reason)`
- **ctor** `takeSectionHolders()`

