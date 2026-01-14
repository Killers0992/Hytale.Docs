# server/core/modules/entitystats/asset/condition/EnvironmentCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/asset/condition/EnvironmentCondition.java`

## Types

### class `EnvironmentCondition`

```java
public class EnvironmentCondition extends Condition /* */
```

#### Fields

- `BlockChunk blockChunkComponent`
- `Store<ChunkStore> chunkComponentStore`
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `BuilderCodec<EnvironmentCondition> CODEC`  
  _final_
- `int environmentId`
- `int[] environments`  
  _protected_
- `return false`
- `Vector3d position`
- `TransformComponent transformComponent`
- `String[] unknownEnvironments`  
  _protected_
- `World world`

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean eval0(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> ref, @Nonnull Instant currentTime)`  
  _public_
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getEnvironment(position)`
- **method** `int[] getEnvironments()`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(this.environments == null && this.unknownEnvironments != null)`
- **ctor** `toArray()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

