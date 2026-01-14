# server/core/modules/collision/BlockCollisionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/BlockCollisionProvider.java`

## Types

### class `BlockCollisionProvider`

```java
public class BlockCollisionProvider implements BoxBlockIterator.BoxIterationConsumer /* */
```

#### Fields

- `IBlockTracker activeTriggers`  
  _protected_
- `BlockDataProvider blockData`  
  _final_
- `int blockX`
- `int blockX`
- `int blockY`
- `int blockY`
- `int blockZ`
- `int blockZ`
- `BlockBoundingBoxes boundingBoxes`
- `BlockBoundingBoxes boundingBoxes`
- `Box box`
- `BoxBlockIntersectionEvaluator boxBlockIntersectionEvaluator`  
  _final_
- `Box[] boxes`
- `Box[] boxes`
- `boolean canCollide`
- `boolean canCollide`
- `BlockContactData collision`
- `BlockContactData collision`
- `IBlockCollisionConsumer collisionConsumer`  
  _protected_
- `return collisionData`
- `return collisionData`
- `double collisionEnd`
- `IBlockCollisionConsumer.Result collisionState`  
  _protected_
- `BlockTracker collisionTracker`  
  _final_
- `int count`
- `< count`
- `< count`
- `int damage`
- `int damage`
- `BlockContactData damageCollisionData`
- `CollisionTracker damageTracker`  
  _final_
- `Fluid fluid`
- `Fluid fluid`
- `Box fluidBox`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean isFarDistance`
- `Vector3d motion`  
  _protected_
- `MovingBoxBoxCollisionEvaluator movingBoxBoxCollisionEvaluator`  
  _final_
- `Vector3i p`
- `Vector3i position`
- `Vector3i position`
- `boolean processCollision`
- `boolean processCollision`
- `boolean processDamage`
- `boolean processDamage`
- `double relativeStopDistance`  
  _protected_
- `boolean reportOverlaps`  
  _protected_
- `int requestedCollisionMaterials`  
  _protected_
- `IBlockCollisionConsumer.Result result`
- `IBlockCollisionConsumer.Result result`
- `IBlockCollisionConsumer.Result result`
- `IBlockCollisionConsumer.Result result`
- `IBlockCollisionConsumer.Result result`
- `boolean trigger`
- `boolean trigger`
- `BlockContactData triggerCollisionData`
- `CollisionTracker triggerTracker`  
  _final_
- `return true`
- `return true`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **method** `boolean accept(long x, long y, long z)`  
  _public_
- **ctor** `assign(this.movingBoxBoxCollisionEvaluator)`
- **ctor** `assign(this.movingBoxBoxCollisionEvaluator)`
- **method** `new BlockDataProvider()`
- **method** `new BlockTracker()`
- **method** `new Box(Box.UNIT)`
- **method** `new BoxBlockIntersectionEvaluator()`
- **ctor** `canCollide()`
- **ctor** `canCollide(2)`
- **method** `boolean canCollide()`  
  _protected_
- **method** `boolean canCollide(int collisionMaterials)`  
  _protected_
- **ctor** `canCollide()`
- **ctor** `canCollide(2)`
- **method** `void cast(@Nonnull World world, @Nonnull Box collider, @Nonnull Vector3d pos, @Nonnull Vector3d v, @Nonnull IBlockCollisionConsumer collisionConsumer, @Nonnull IBlockTracker activeTriggers, double collisionStop)`  
  _public_
- **ctor** `castIterative(collider, pos, v, collisionStop)`
- **method** `void castIterative(@Nonnull Box collider, @Nonnull Vector3d pos, @Nonnull Vector3d v, double collisionStop)`  
  _protected_
- **ctor** `castShortDistance(collider, pos, v)`
- **method** `void castShortDistance(@Nonnull Box collider, @Nonnull Vector3d pos, @Nonnull Vector3d v)`  
  _protected_
- **ctor** `clamp(collisionStop, 0.0D, 1.0D)`
- **ctor** `cleanup()`
- **method** `new CollisionTracker()`
- **method** `new CollisionTracker()`
- **ctor** `for(Box box : boxes)`
- **ctor** `for(i = 0; i < count; i++)`
- **ctor** `for(i = 0; i < count; i++)`
- **ctor** `for(Box box : boxes)`
- **ctor** `for(Box box : boxes)`
- **ctor** `generateTriggerExit()`
- **ctor** `generateTriggerExit()`
- **method** `void generateTriggerExit()`  
  _protected_
- **ctor** `getBlockBoundingBoxes()`
- **ctor** `getBlockBoundingBoxes()`
- **ctor** `getBlockDamage()`
- **ctor** `getBlockDamage()`
- **ctor** `getContactData(i)`
- **ctor** `getContactData(i)`
- **ctor** `getContactData(blockX, blockY, blockZ)`
- **ctor** `getContactData(blockX, blockY, blockZ)`
- **ctor** `getCount()`
- **ctor** `getCount()`
- **ctor** `getDetailBoxes()`
- **ctor** `getDetailBoxes()`
- **ctor** `getFillHeight()`
- **ctor** `getFillHeight()`
- **ctor** `getFluid()`
- **ctor** `getFluid()`
- **ctor** `getPosition(i)`
- **ctor** `getPosition(i)`
- **ctor** `getPosition(i)`
- **ctor** `if(isFarDistance)`
- **ctor** `if(trigger)`
- **ctor** `if(damage != 0)`
- **ctor** `if(trigger)`
- **ctor** `if(processDamage || processCollision)`
- **ctor** `if(processDamage)`
- **ctor** `if(trigger)`
- **ctor** `if(damageCollisionData != null)`
- **ctor** `if(trigger)`
- **ctor** `if(processCollision)`
- **ctor** `if(processDamage)`
- **ctor** `if(collisionData == null)`
- **ctor** `if(collisionData == null)`
- **ctor** `if(this.movingBoxBoxCollisionEvaluator.collisionStart < this.relativeStopDistance)`
- **ctor** `initialize(world)`
- **ctor** `isBelowMovementThreshold(v)`
- **ctor** `isTrigger()`
- **method** `new MovingBoxBoxCollisionEvaluator()`
- **method** `boolean next()`  
  _public_
- **ctor** `offsetPosition(v)`
- **ctor** `onCollision(blockX, blockY, blockZ, this.motion, this.boxBlockIntersectionEvaluator, this.blockData, box)`
- **ctor** `onCollision(x, y, z, this.motion, this.boxBlockIntersectionEvaluator, this.blockData, this.fluidBox)`
- **ctor** `onCollision(blockX, blockY, blockZ, this.motion, this.movingBoxBoxCollisionEvaluator, this.blockData, box)`
- **ctor** `onCollision(blockX, blockY, blockZ, this.motion, this.movingBoxBoxCollisionEvaluator, this.blockData, box)`
- **ctor** `onCollision(x, y, z, this.motion, this.movingBoxBoxCollisionEvaluator, this.blockData, this.fluidBox)`
- **ctor** `onCollisionDamage(blockX, blockY, blockZ, this.motion, this.boxBlockIntersectionEvaluator, this.blockData)`
- **ctor** `onCollisionDamage(x, y, z, this.motion, this.boxBlockIntersectionEvaluator, this.blockData)`
- **ctor** `onCollisionFinished()`
- **ctor** `onCollisionSliceFinished()`
- **method** `return onSliceFinished()`
- **method** `boolean onSliceFinished()`  
  _protected_
- **ctor** `originX(x)`
- **ctor** `originX(x)`
- **ctor** `originY(y)`
- **ctor** `originY(y)`
- **ctor** `originZ(z)`
- **ctor** `originZ(z)`
- **ctor** `probeCollisionDamage(blockX, blockY, blockZ, this.motion, this.movingBoxBoxCollisionEvaluator, this.blockData)`
- **method** `boolean processBlockDynamic(int x, int y, int z)`  
  _protected_
- **ctor** `processBlockDynamicFluid(x, y, z, fluid, damageCollisionData, true)`
- **method** `void processBlockDynamicFluid(int x, int y, int z, @Nonnull Fluid fluid, BlockContactData damageCollisionData, boolean isSubmergeFluid)`  
  _protected_
- **method** `boolean processBlockStatic(int x, int y, int z)`  
  _protected_
- **ctor** `processBlockStaticFluid(x, y, z, fluid, true)`
- **method** `void processBlockStaticFluid(int x, int y, int z, @Nonnull Fluid fluid, boolean submergeFluid)`  
  _protected_
- **ctor** `processDamageDynamic(blockX, blockY, blockZ, damageCollisionData)`
- **ctor** `processDamageDynamic(x, y, z, damageCollisionData)`
- **method** `BlockContactData processDamageDynamic(int blockX, int blockY, int blockZ, @Nullable BlockContactData collisionData)`  
  _protected_
- **ctor** `processTriggerDynamic(blockX, blockY, blockZ, triggerCollisionData)`
- **ctor** `processTriggerDynamic(blockX, blockY, blockZ, triggerCollisionData)`
- **method** `BlockContactData processTriggerDynamic(int blockX, int blockY, int blockZ, @Nullable BlockContactData collisionData)`  
  _protected_
- **ctor** `read(x, y, z)`
- **ctor** `read(x, y, z)`
- **ctor** `reset()`
- **ctor** `reset()`
- **ctor** `return(this.collisionState == IBlockCollisionConsumer.Result.CONTINUE)`
- **ctor** `return(this.collisionState != IBlockCollisionConsumer.Result.STOP_NOW)`
- **ctor** `return(this.collisionState != IBlockCollisionConsumer.Result.STOP_NOW)`
- **ctor** `setComputeOverlaps(reportOverlaps)`
- **ctor** `setDamageAndSubmerged(damage, false)`
- **ctor** `setDamageAndSubmerged(damage, false)`
- **ctor** `setDamageAndSubmerged(damage, false)`
- **ctor** `setMove(pos, v)`
- **method** `void setReportOverlaps(boolean reportOverlaps)`  
  _public_
- **method** `void setRequestedCollisionMaterials(int requestedCollisionMaterials)`  
  _public_
- **ctor** `trackNew(blockX, blockY, blockZ)`
- **ctor** `trackNew(blockX, blockY, blockZ)`
- **ctor** `trackNew(blockX, blockY, blockZ)`
- **ctor** `trackNew(blockX, blockY, blockZ)`
- **ctor** `trackNew(blockX, blockY, blockZ)`
- **ctor** `trackNew(x, y, z)`
- **ctor** `trackNew(blockX, blockY, blockZ, this.movingBoxBoxCollisionEvaluator, this.blockData)`
- **ctor** `trackNew(blockX, blockY, blockZ, this.movingBoxBoxCollisionEvaluator, this.blockData)`
- **ctor** `untrack(p.x, p.y, p.z)`
- **ctor** `updateStopDistance(result)`
- **ctor** `updateStopDistance(result)`
- **ctor** `updateStopDistance(result)`
- **ctor** `updateStopDistance(result)`
- **method** `void updateStopDistance(@Nullable IBlockCollisionConsumer.Result result)`  
  _protected_

