# server/core/entity/ExplosionUtils.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/ExplosionUtils.java`

## Types

### class `ExplosionUtils`

```java
public class ExplosionUtils
```

#### Fields

- `Vector3d blockPosition`
- `BlockType blockType`
- `Box boundingBox`
- `BoundingBox boundingBoxComponent`
- `boolean canDamageBlock`
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `float damage`
- `float damageDistance`
- `float damageScale`
- `float DEBUG_BLOCK_HIT_ALPHA`  
  _final_
- `float DEBUG_BLOCK_HIT_SCALE`  
  _final_
- `float DEBUG_BLOCK_HIT_TIME`  
  _final_
- `Vector3f DEBUG_BLOCK_RADIUS_COLOR`  
  _final_
- `int DEBUG_BLOCK_RADIUS_TIME`  
  _final_
- `Vector3f DEBUG_ENTITY_RADIUS_COLOR`  
  _final_
- `int DEBUG_ENTITY_RADIUS_TIME`  
  _final_
- `Vector3f DEBUG_POTENTIAL_TARGET_COLOR`  
  _final_
- `int DEBUG_POTENTIAL_TARGET_TIME`  
  _final_
- `boolean DEBUG_SHAPES`  
  _final_
- `Vector3d diff`
- `Vector3d direction`
- `Vector3d direction`
- `double distance`
- `double distance`
- `float entityDamageRadius`
- `Vector3d entityHitPos`
- `Vector3d entityPosition`
- `int explosionBlockRadius`
- `float explosionDamage`
- `float explosionFalloff`
- `return false`
- `return false`
- `return false`
- `return false`
- `BlockGathering gathering`
- `ItemTool itemTool`
- `KnockbackComponent knockbackComponent`
- `KnockbackComponent> knockbackComponentType`
- `Knockback knockbackConfig`
- `float normalizedDistance`
- `ObjectArrayList objectArrayList`
- `ObjectOpenHashSet objectOpenHashSet`
- `ObjectOpenHashSet objectOpenHashSet`
- `ObjectOpenHashSet<Vector3i> objectOpenHashSet1`
- `int posX`
- `int posY`
- `int posZ`
- `ThreadLocalRandom random`
- `int setBlockSettings`
- `Vector3i targetBlockPos`
- `Vector3d targetBlockPosD`
- `Vector3d targetBlockPosition`
- `Vector3d targetPosition`
- `TransformComponent targetTransformComponent`
- `Velocity targetVelocityComponent`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `add(direction)`
- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `add(targetBlockPos)`
- **ctor** `calculateBlockDamageScale(damageDistance, explosionBlockRadius, config.blockDamageFalloff)`
- **method** `float calculateBlockDamageScale(float distance, float radius, float fallOff)`  
  _static_
- **method** `void collectPotentialTargets(@Nonnull Set<Ref<EntityStore>> targetRefs, @Nonnull List<Ref<EntityStore>> potentialTargetRefs, @Nonnull Vector3d startPosition, @Nonnull Vector3d endPosition, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _static_
- **ctor** `current()`
- **ctor** `distanceTo(targetBlockPosition)`
- **ctor** `distanceTo(targetBlockPosD)`
- **ctor** `floor(position.x)`
- **ctor** `floor(position.y)`
- **ctor** `floor(position.z)`
- **ctor** `for(Vector3i targetBlock : objectOpenHashSet)`
- **ctor** `for(Ref<EntityStore> potentialTarget : potentialTargetRefs)`
- **ctor** `for(Ref<EntityStore> targetRef : targetRefs)`
- **ctor** `getAsset(blockTypeId)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getComponent(targetRef, knockbackComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getGathering()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(!config.damageBlocks && !config.damageEntities)`
- **ctor** `if(config.damageEntities)`
- **ctor** `if(config.damageEntities && config.entityDamageRadius > config.blockDamageRadius)`
- **ctor** `if(config.damageEntities)`
- **ctor** `if(targetBlockPos == null)`
- **ctor** `if(config.damageEntities)`
- **ctor** `if(config.damageEntities)`
- **ctor** `if(chunkReference == null)`
- **ctor** `if(blockTypeId == 0 || blockTypeId == 1)`
- **ctor** `if(!damageBlocks)`
- **ctor** `if(distance >= radius)`
- **ctor** `if(damage > 0.0F)`
- **ctor** `if(knockbackConfig != null)`
- **ctor** `if(knockbackComponent == null)`
- **ctor** `indexChunkFromBlock(targetBlockPos.x, targetBlockPos.z)`
- **ctor** `intersectsLine(startPosition, endPosition)`
- **method** `boolean isValidTargetBlock(int blockTypeId, boolean damageBlocks)`  
  _static_
- **method** `new KnockbackComponent()`
- **ctor** `length()`
- **ctor** `normalize()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectOpenHashSet()`
- **method** `new ObjectOpenHashSet()`
- **method** `new ObjectOpenHashSet()`
- **ctor** `offset(entityPosition)`
- **method** `void performExplosion(@Nonnull Damage.Source damageSource, @Nonnull Vector3d position, @Nonnull ExplosionConfig config, @Nullable Ref<EntityStore> ignoreRef, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull ComponentAccessor<ChunkStore> chunkStore)`  
  _static_
- **ctor** `pow(normalizedDistance, fallOff)`
- **method** `boolean processPotentialEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d startPosition, @Nonnull Vector3d endPosition, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _static_
- **method** `void processTargetBlocks(@Nonnull Vector3d position, @Nonnull ExplosionConfig config, @Nullable Ref<EntityStore> ignoreRef, @Nonnull Set<Ref<EntityStore>> targetRefs, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull ComponentAccessor<ChunkStore> chunkStore)`  
  _static_
- **method** `void processTargetEntities(@Nonnull ExplosionConfig config, @Nonnull Vector3d position, @Nonnull Damage.Source damageSource, @Nullable Ref<EntityStore> ignoreRef, @Nonnull Set<Ref<EntityStore>> targetRefs, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _static_
- **ctor** `processTargetEntity(config, targetRef, position, damageSource, commandBuffer)`
- **method** `void processTargetEntity(@Nonnull ExplosionConfig config, @Nonnull Ref<EntityStore> targetRef, @Nonnull Vector3d position, @Nonnull Damage.Source damageSource, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _static_
- **ctor** `requireNonNull(objectArrayList)`
- **ctor** `subtract(position)`
- **ctor** `subtract(position)`
- **method** `new Vector3f(1.0F, 1.0F, 0.0F)`
- **method** `new Vector3f(1.0F, 0.5F, 0.5F)`
- **method** `new Vector3f(0.5F, 1.0F, 0.5F)`

