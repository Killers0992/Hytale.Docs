# server/core/modules/entity/livingentity/LivingEntityEffectSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/livingentity/LivingEntityEffectSystem.java`

## Types

### class `LivingEntityEffectSystem`

```java
public class LivingEntityEffectSystem extends EntityTickingSystem<EntityStore> implements DisableProcessingAssert
```

#### Fields

- `Int2ObjectMap<ActiveEntityEffect> activeEffects`
- `ActiveEntityEffect activeEntityEffect`
- `Box boundingBox`
- `BoundingBox boundingBoxComponent`
- `LocalCachedChunkAccessor chunkAccessor`
- `Store<ChunkStore> chunkComponentStore`
- `Ref<ChunkStore> chunkRef`
- `EffectControllerComponent effectControllerComponent`
- `Entity entity`
- `EntityEffect entityEffect`
- `EntityEffect> entityEffectAssetMap`
- `int entityEffectIndex`
- `Ref<EntityStore> entityRef`
- `EntityStatMap entityStatMapComponent`
- `return false`
- `return false`
- `boolean invalidated`
- `boolean invulnerable`
- `ObjectIterator<ActiveEntityEffect> iterator`
- `LivingEntity livingEntity`
- `WorldChunk localChunk`
- `Vector3d position`
- `float tickDelta`
- `TransformComponent transformComponent`
- `return true`
- `World world`
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **method** `boolean canApplyEffect(@Nonnull Ref<EntityStore> ownerRef, @Nonnull EntityEffect entityEffect, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `getActiveEffects()`
- **ctor** `getAsset(entityEffectIndex)`
- **ctor** `getAssetMap()`
- **ctor** `getBoundingBox()`
- **ctor** `getChunkRef()`
- **ctor** `getComponentType()`
- **ctor** `getEntity(index, archetypeChunk)`
- **ctor** `getEntityEffectIndex()`
- **ctor** `getGatherDamageGroup()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(entityEffect == null)`
- **ctor** `if(invalidated)`
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `invalidateCache()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `setInvulnerable(invulnerable)`
- **ctor** `setRecalculate(true)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tick(commandBuffer, entityRef, entityEffect, entityStatMapComponent, tickDelta)`

