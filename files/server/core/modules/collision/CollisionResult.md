# server/core/modules/collision/CollisionResult.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/CollisionResult.java`

## Types

### class `CollisionResult`

```java
public class CollisionResult implements BoxBlockIterator.BoxIterationConsumer
```

#### Fields

- `Object arg4`
- `Object arg7`
- `Comparator<BlockCollisionData> BLOCK_COLLISION_DATA_COMPARATOR`  
  _final_
- `BlockCollisionData blockCollisionData`
- `ObjectArrayList<BlockCollisionData> blockCollisionDataFreePool`
- `CollisionDataArray<BlockCollisionData> blockCollisions`  
  _final_
- `CollisionDataArray<BlockCollisionData> blockSlides`  
  _final_
- `CollisionDataArray<BlockCollisionData> blockTriggers`  
  _final_
- `BlockType blockType`
- `BlockType blockType`
- `s blockType`
- `String blockTypeId`
- `BoxBlockIntersectionEvaluator boxBlockIntersection`  
  _final_
- `InteractionChain chain`
- `ObjectArrayList<CharacterCollisionData> characterCollisionDataFreePool`
- `CollisionDataArray<CharacterCollisionData> characterCollisions`  
  _final_
- `boolean checkForCharacterCollisions`  
  _private_
- `WorldChunk chunk`
- `WorldChunk chunk`
- `CollisionConfig collisionConfig`  
  _final_
- `List<Entity> collisionEntities`  
  _public_
- `InteractionContext context`
- `boolean continueAfterCollision`  
  _private_
- `int damageToEntities`
- `int damageToEntity`
- `return damageToEntity`
- `int filler`
- `Fluid fluidType`
- `Fluid fluidType`
- `block haveCol`
- `boolean haveCollision`
- `boolean haveNoCollision`  
  _private_
- `int i`
- `int i`
- `int i`
- `long index`
- `String interactions`
- `String interactions`
- `String interactionsEnter`
- `Predicate<CollisionConfig> isNonWalkable`  
  _public_
- `boolean isNoSlideCollision`
- `boolean isSliding`  
  _public_
- `int l`
- `LongSet lastTriggers`  
  _private_
- `HytaleLogger logger`  
  _private_
- `LongIterator<Long> longIterator`
- `int matches`
- `MovingBoxBoxCollisionEvaluator movingBoxBoxCollision`  
  _final_
- `LongSet newTriggers`  
  _private_
- `s numDet`
- `int numDetails`
- `< numDetails`
- `Long old`
- `boolean oldState`
- `return oldState`
- `BlockPosition pos`
- `RootInteraction root`
- `< size`
- `BlockCollisionData slide`
- `double slideEnd`  
  _public_
- `double slideStart`  
  _public_
- `block start`
- `unwalkable start`
- `block start`
- `block start`
- `LongSet temp`
- `CollisionDataArray<BlockCollisionData> triggerBlocks`
- `BlockCollisionData triggerCollision`
- `return true`
- `int validate`  
  _public_
- `int walkableMaterialMask`  
  _private_
- `World world`
- `World world`
- `int x`
- `int x`
- `int y`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **method** `boolean accept(long x, long y, long z)`  
  _public_
- **method** `void acquireCollisionModule()`  
  _public_
- **method** `void addCollision(@Nonnull IBlockCollisionEvaluator blockCollisionEvaluator, int index)`  
  _public_
- **ctor** `addCollision(this.movingBoxBoxCollision, hitboxIndex)`
- **method** `void addSlide(@Nonnull IBlockCollisionEvaluator blockCollisionEvaluator, int index)`  
  _public_
- **ctor** `addSlide(this.movingBoxBoxCollision, hitboxIndex)`
- **method** `void addTrigger(@Nonnull IBlockCollisionEvaluator blockCollisionEvaluator, int index)`  
  _public_
- **ctor** `addTrigger(this.movingBoxBoxCollision, hitboxIndex)`
- **ctor** `addTrigger(this.movingBoxBoxCollision, hitboxIndex)`
- **ctor** `alloc()`
- **ctor** `alloc()`
- **ctor** `alloc()`
- **ctor** `alloc()`
- **method** `CharacterCollisionData allocCharacterCollision()`  
  _public_
- **method** `new BlockPosition(x, y, z)`
- **method** `new BoxBlockIntersectionEvaluator()`
- **ctor** `clear()`
- **method** `new CollisionConfig()`
- **method** `public CollisionResult()`
- **method** `public CollisionResult(boolean enableSlides, boolean enableCharacters)`
- **method** `int defaultTriggerBlocksProcessing(@Nonnull InteractionManager manager, @Nonnull Entity entity, @Nonnull Ref<EntityStore> ref, boolean executeTriggers, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void disableCharacterCollisions()`  
  _public_
- **ctor** `disableCharacterCollisions()`
- **method** `void disableDamageBlocks()`  
  _public_
- **method** `void disableSlides()`  
  _public_
- **method** `void disableTriggerBlocks()`  
  _public_
- **ctor** `doCollisionInteraction(manager, InteractionType.CollisionEnter, ref, interactionsEnter, pos, componentAccessor)`
- **ctor** `doCollisionInteraction(manager, InteractionType.Collision, ref, interactions, pos, componentAccessor)`
- **method** `void doCollisionInteraction(@Nonnull InteractionManager manager, @Nonnull InteractionType type, @Nonnull Ref<EntityStore> ref, @Nonnull String interactions, @Nonnull BlockPosition pos, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _private_
- **method** `void enableCharacterCollsions()`  
  _public_
- **method** `void enableDamageBlocks()`  
  _public_
- **method** `void enableSlides()`  
  _public_
- **ctor** `enableSlides()`
- **method** `void enableTriggerBlocks()`  
  _public_
- **ctor** `for(int i = 1; i < this.blockSlides.getCount()`
- **ctor** `for(int i = 0, size = triggerBlocks.size()`
- **ctor** `for(LongIterator<Long> longIterator = this.lastTriggers.iterator()`
- **ctor** `for(int i = 0; i < numDetails; i++)`
- **ctor** `forgetFirst()`
- **ctor** `forgetFirst()`
- **method** `BlockCollisionData forgetFirstBlockCollision()`  
  _public_
- **method** `CharacterCollisionData forgetFirstCharacterCollision()`  
  _public_
- **ctor** `forInteraction(manager, ref, type, componentAccessor)`
- **ctor** `get(0)`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `get(l)`
- **ctor** `get(i)`
- **ctor** `get(InteractionType.CollisionEnter)`
- **ctor** `get(InteractionType.CollisionEnter)`
- **ctor** `get(InteractionType.Collision)`
- **ctor** `get(InteractionType.Collision)`
- **ctor** `get(InteractionType.CollisionLeave)`
- **ctor** `get(InteractionType.CollisionLeave)`
- **method** `BlockCollisionData getBlockCollision(int i)`  
  _public_
- **method** `int getBlockCollisionCount()`  
  _public_
- **ctor** `getBlockType(triggerCollision.x, triggerCollision.y, triggerCollision.z)`
- **ctor** `getBlockType(x, y, z)`
- **ctor** `getBoundingBoxOffsetX()`
- **ctor** `getBoundingBoxOffsetY()`
- **ctor** `getBoundingBoxOffsetZ()`
- **method** `BoxBlockIntersectionEvaluator getBoxBlockIntersection()`  
  _public_
- **method** `int getCharacterCollisionCount()`  
  _public_
- **method** `int getCollisionByMaterial()`  
  _public_
- **ctor** `getCollisionByMaterial()`
- **method** `List<Entity> getCollisionEntities()`  
  _public_
- **method** `CollisionConfig getConfig()`  
  _public_
- **ctor** `getCount()`
- **ctor** `getCount()`
- **ctor** `getDetailCount()`
- **ctor** `getFiller(triggerCollision.x, triggerCollision.y, triggerCollision.z)`
- **ctor** `getFirst()`
- **ctor** `getFirst()`
- **method** `BlockCollisionData getFirstBlockCollision()`  
  _public_
- **method** `CharacterCollisionData getFirstCharacterCollision()`  
  _public_
- **ctor** `getId()`
- **method** `HytaleLogger getLogger()`  
  _public_
- **method** `MovingBoxBoxCollisionEvaluator getMovingBoxBoxCollision()`  
  _public_
- **ctor** `getRootInteractionOrUnknown(interactions)`
- **method** `CollisionDataArray<BlockCollisionData> getTriggerBlocks()`  
  _public_
- **ctor** `getTriggerBlocks()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `if(slide.collisionStart <= this.slideEnd && /* 193 */ slide.collisionEnd > this.slideEnd)`
- **ctor** `if(this.slideEnd > 1.0D)`
- **ctor** `if(blockCollisionData.collisionStart <= distance)`
- **ctor** `if(triggerCollision.blockType != null)`
- **ctor** `if(damageToEntities > damageToEntity)`
- **ctor** `if(executeTriggers && entity instanceof com.hypixel.hytale.server.core.entity.LivingEntity)`
- **ctor** `if(chunk != null)`
- **ctor** `if(interactionsEnter != null || interactions != null)`
- **ctor** `if(filler != 0)`
- **ctor** `if(interactions != null)`
- **ctor** `if(chunk != null)`
- **ctor** `if(interactions != null)`
- **ctor** `if(this.logger != null)`
- **ctor** `if(numDetails <= 1)`
- **method** `else if(this.logger != null)`
- **ctor** `if(this.logger != null)`
- **ctor** `if(this.collisionConfig.blockCanCollide)`
- **ctor** `if(this.movingBoxBoxCollision.onGround)`
- **ctor** `if(!haveCollision)`
- **ctor** `if(this.collisionConfig.blockCanTrigger)`
- **ctor** `if(this.logger != null)`
- **ctor** `if(this.logger != null)`
- **ctor** `if(haveCollision)`
- **ctor** `if(this.logger != null)`
- **ctor** `if(this.logger != null)`
- **ctor** `initChain(type, context, root, -1, pos, false)`
- **ctor** `isCheckDamageBlocks()`
- **method** `boolean isCheckingDamageBlocks()`  
  _public_
- **method** `boolean isCheckingForCharacterCollisions()`  
  _public_
- **method** `boolean isCheckingTriggerBlocks()`  
  _public_
- **ctor** `isCheckTriggerBlocks()`
- **ctor** `isCollidingWithDamageBlocks()`
- **method** `boolean isComputeOverlaps()`  
  _public_
- **ctor** `isComputeOverlaps()`
- **method** `boolean isDamageBlocking()`  
  _public_
- **ctor** `iterate(collider, pos, direction, length, this)`
- **method** `void iterateBlocks(@Nonnull Box collider, @Nonnull Vector3d pos, @Nonnull Vector3d direction, double length, boolean stopOnCollisionFound)`  
  _public_
- **method** `new LongOpenHashSet()`
- **method** `new LongOpenHashSet()`
- **method** `new MovingBoxBoxCollisionEvaluator()`
- **method** `BlockCollisionData newCollision()`  
  _public_
- **method** `BlockCollisionData newSlide()`  
  _public_
- **method** `BlockCollisionData newTrigger()`  
  _public_
- **ctor** `next()`
- **method** `boolean next()`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `pack(x, y, z)`
- **method** `void process()`  
  _public_
- **ctor** `processCollisionResult(haveCollision, 0)`
- **ctor** `processCollisionResult(haveCollision, i)`
- **method** `void processCollisionResult(boolean haveCollision, int hitboxIndex)`  
  _private_
- **method** `void pruneTriggerBlocks(double distance)`  
  _public_
- **ctor** `putMetaObject(Interaction.TARGET_BLOCK_RAW, pos)`
- **ctor** `queueExecuteChain(chain)`
- **ctor** `remove(l)`
- **method** `void reset()`  
  _public_
- **ctor** `reset()`
- **ctor** `reset()`
- **ctor** `reset()`
- **ctor** `reset()`
- **ctor** `return(this.continueAfterCollision || this.haveNoCollision)`
- **ctor** `return(this.logger != null)`
- **ctor** `setCheckDamageBlocks(true)`
- **ctor** `setCheckDamageBlocks(false)`
- **ctor** `setCheckForOnGround(enableSlides)`
- **ctor** `setCheckForOnGround(false)`
- **ctor** `setCheckForOnGround(true)`
- **ctor** `setCheckTriggerBlocks(true)`
- **ctor** `setCheckTriggerBlocks(false)`
- **ctor** `setCollideWithDamageBlocks(blocking)`
- **method** `void setCollisionByMaterial(int collidingMaterials)`  
  _public_
- **ctor** `setCollisionByMaterial(collidingMaterials)`
- **method** `void setCollisionByMaterial(int collidingMaterials, int walkableMaterials)`  
  _public_
- **ctor** `setCollisionByMaterial(collidingMaterials)`
- **ctor** `setCollisionByMaterial(4)`
- **method** `void setCollisionEntities(List<Entity> collisionEntities)`  
  _public_
- **method** `void setComputeOverlaps(boolean computeOverlaps)`  
  _public_
- **ctor** `setComputeOverlaps(computeOverlaps)`
- **method** `boolean setDamageBlocking(boolean blocking)`  
  _public_
- **method** `void setDefaultBlockCollisionPredicate()`  
  _public_
- **ctor** `setDefaultBlockCollisionPredicate()`
- **ctor** `setDefaultBlockCollisionPredicate()`
- **ctor** `setDefaultCollisionBehaviour()`
- **method** `void setDefaultCollisionBehaviour()`  
  _public_
- **ctor** `setDefaultCollisionBehaviour()`
- **method** `void setDefaultNonWalkablePredicate()`  
  _public_
- **ctor** `setDefaultNonWalkablePredicate()`
- **ctor** `setDefaultNonWalkablePredicate()`
- **method** `void setDefaultPlayerSettings()`  
  _public_
- **ctor** `setDefaultWalkableBehaviour()`
- **method** `void setDefaultWalkableBehaviour()`  
  _public_
- **method** `void setLogger(HytaleLogger logger)`  
  _public_
- **method** `void setNonWalkablePredicate(Predicate<CollisionConfig> classifier)`  
  _public_
- **ctor** `setWalkableByMaterial(walkableMaterials)`
- **method** `void setWalkableByMaterial(int walkableMaterial)`  
  _public_
- **ctor** `setWalkableByMaterial(5)`
- **ctor** `setWalkableByMaterial(15)`
- **method** `boolean shouldLog()`  
  _public_
- **ctor** `sort(BasicCollisionData.COLLISION_START_COMPARATOR)`
- **ctor** `sort(BasicCollisionData.COLLISION_START_COMPARATOR)`
- **ctor** `sort(BasicCollisionData.COLLISION_START_COMPARATOR)`
- **ctor** `sort(BLOCK_COLLISION_DATA_COMPARATOR)`
- **ctor** `thenComparingDouble(a -> a.collisionEnd)`
- **ctor** `this(true, false)`
- **ctor** `unpackX(filler)`
- **ctor** `unpackY(filler)`
- **ctor** `unpackZ(filler)`
- **ctor** `updateDamageWalkableFlag()`
- **ctor** `updateDamageWalkableFlag()`
- **method** `void updateDamageWalkableFlag()`  
  _protected_
- **ctor** `while(l >= 0)`

