# server/core/modules/entitystats/asset/condition/SuffocatingCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/asset/condition/SuffocatingCondition.java`

## Types

### class `SuffocatingCondition`

```java
public class SuffocatingCondition extends Condition /* */
```

#### Fields

- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `BuilderCodec<SuffocatingCondition> CODEC`  
  _final_
- `Entity entity`
- `return false`
- `return false`
- `int fluidId`
- `LivingEntity livingEntity`
- `Transform lookVec`
- `BlockMaterial material`
- `long packed`
- `Vector3d position`
- `World world`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `canBreathe(ref, material, fluidId, componentAccessor)`
- **method** `boolean eval0(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> ref, @Nonnull Instant currentTime)`  
  _public_
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getEntity(ref, componentAccessor)`
- **ctor** `getLook(ref, componentAccessor)`
- **ctor** `getPosition()`
- **ctor** `getWorld()`
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `indexChunkFromBlock(position.x, position.z)`
- **method** `protected SuffocatingCondition()`
- **method** `public SuffocatingCondition(boolean inverse)`
- **ctor** `super(inverse)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `unpackRight(packed)`

