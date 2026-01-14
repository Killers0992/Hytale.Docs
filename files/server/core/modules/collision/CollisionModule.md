# server/core/modules/collision/CollisionModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/CollisionModule.java`

## Types

### class `CollisionModule`

```java
public class CollisionModule extends JavaPlugin /* */
```

#### Fields

- `Box _collider`
- `boolean _intersections`
- `Vector3d _pos`
- `Vector3d _pos`
- `Object> _predicate`
- `Object _t`
- `boolean _triggerBlocks`
- `Archetype<EntityStore> archetype`
- `BoxBlockIntersectionEvaluator blockBox`
- `double blockExtent`
- `s blockType`
- `s blockType`
- `Box boundingBox`
- `int boundingBoxX`
- `int boundingBoxX`
- `int boundingBoxX`
- `int boundingBoxY`
- `int boundingBoxY`
- `int boundingBoxY`
- `int boundingBoxZ`
- `int boundingBoxZ`
- `int boundingBoxZ`
- `BoxBlockIntersectionEvaluator boxBlockIntersection`
- `BoxBlockIntersectionEvaluator boxBlockIntersectionEvaluator`
- `int code`
- `int code`
- `return code`
- `int code`
- `CollisionConfig coll`
- `Vector3d coll`
- `CollisionConfig coll`
- `CollisionConfig coll`
- `CollisionConfig coll`
- `CollisionConfig coll`
- `findBlockCollisionIterative collider`
- `Start collider`
- `line collider`
- `List<Entity> collisionEntities`
- `Config<CollisionModuleConfig> config`  
  _final_
- `CollisionModuleConfig config`
- `CollisionModuleConfig config`
- `BlockCollisionData data`
- `BlockBoundingBoxes.RotatedVariantBoxes defaultBox`
- `Entity entity`
- `BoundingBox entityBoundingBoxComponent`
- `TransformComponent entityTransformComponent`
- `double extentMax`  
  _private_
- `return false`
- `return false`
- `return false`
- `block haveCol`
- `boolean haveCollision`
- `int i`
- `int i`
- `int i`
- `int i`
- `s index`
- `CollisionModule instance`  
  _static_
- `return instance`
- `boolean isFarDistance`
- `return isFarDistance`
- `boolean isProjectile`
- `Predicate<CollisionConfig> isWalkable`
- `PluginManifest MANIFEST`  
  _final_
- `is Max`
- `double maximumExtent`
- `double minimumThickness`  
  _private_
- `Vector2d minMax`
- `String name`
- `String name`
- `s numDet`
- `int numDetails`
- `< numDetails`
- `int numDetails`
- `< numDetails`
- `int numDetails`
- `< numDetails`
- `Vector3d position`
- `Ref<EntityStore> ref`
- `boolean saveCheckDamageBlock`
- `boolean saveCheckTriggerState`
- `int savedCollisionState`
- `block start`
- `unwalkable start`
- `block start`
- `block start`
- `EntityStore>> tangiableEntitySpatialComponent`
- `double thickness`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `int VALIDATE_INVALID`  
  _final_
- `int VALIDATE_OK`  
  _final_
- `int VALIDATE_ON_GROUND`  
  _final_
- `int VALIDATE_TOUCH_CEIL`  
  _final_
- `World world`

#### Methods / Constructors

- **ctor** `acquireCollisionModule()`
- **ctor** `addImmediateCollision(_pos, aResult, coll, 0)`
- **ctor** `addImmediateCollision(pos, result, coll, hitboxIndex)`
- **method** `void addImmediateCollision(@Nonnull Vector3d pos, @Nonnull CollisionResult result, @Nonnull CollisionConfig coll, int i)`  
  _static_
- **ctor** `addScaled(v, minMax.x)`
- **ctor** `addSlide(boxBlockIntersectionEvaluator, hitboxIndex)`
- **ctor** `addTrigger(boxBlockIntersectionEvaluator, hitboxIndex)`
- **ctor** `addTrigger(boxBlockIntersectionEvaluator, hitboxIndex)`
- **ctor** `booleanValue()`
- **ctor** `booleanValue()`
- **ctor** `build()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `public CollisionModule(@Nonnull JavaPluginInit init)`
- **ctor** `disableDamageBlocks()`
- **ctor** `disableTriggerBlocks()`
- **ctor** `enableDamageBlocks()`
- **ctor** `enableTriggerBlocks()`
- **ctor** `expandBox(0.01D)`
- **ctor** `findBlockCollisionsIterative(world, collider, pos, v, stopOnCollisionFound, result)`
- **method** `void findBlockCollisionsIterative(@Nonnull World world, @Nonnull Box collider, @Nonnull Vector3d pos, @Nonnull Vector3d v, boolean stopOnCollisionFound, @Nonnull CollisionResult result)`  
  _static_
- **ctor** `findBlockCollisionsShortDistance(world, collider, pos, v, result)`
- **method** `void findBlockCollisionsShortDistance(@Nonnull World world, @Nonnull Box collider, @Nonnull Vector3d pos, @Nonnull Vector3d v, @Nonnull CollisionResult result)`  
  _static_
- **ctor** `findCharacterCollisions(pos, v, result, componentAccessor)`
- **method** `void findCharacterCollisions(@Nonnull Vector3d pos, @Nonnull Vector3d v, @Nonnull CollisionResult result, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `boolean findCollisions(@Nonnull Box collider, @Nonnull Vector3d pos, @Nonnull Vector3d v, @Nonnull CollisionResult result, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `return findCollisions(collider, pos, v, true, result, componentAccessor)`
- **method** `boolean findCollisions(@Nonnull Box collider, @Nonnull Vector3d pos, @Nonnull Vector3d v, boolean stopOnCollisionFound, @Nonnull CollisionResult result, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void findIntersections(@Nonnull World world, @Nonnull Box collider, @Nonnull Vector3d pos, @Nonnull CollisionResult result, boolean triggerBlocks, boolean intersections)`  
  _public_
- **ctor** `for(int i = 0; i < collisionEntities.size()`
- **ctor** `for(int i = 0; i < numDetails; i++)`
- **ctor** `for(int i = 0; i < numDetails; i++)`
- **ctor** `for(int i = 0; i < numDetails; i++)`
- **method** `CollisionModule get()`  
  _static_
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get(Rotation.None, Rotation.None, Rotation.None)`
- **ctor** `get(i)`
- **ctor** `get()`
- **ctor** `getArchetype(ref)`
- **ctor** `getBlockCollisionPredicate()`
- **ctor** `getBoundingBox()`
- **ctor** `getBoundingBoxOffsetX()`
- **ctor** `getBoundingBoxOffsetX()`
- **ctor** `getBoundingBoxOffsetX()`
- **ctor** `getBoundingBoxOffsetY()`
- **ctor** `getBoundingBoxOffsetY()`
- **ctor** `getBoundingBoxOffsetY()`
- **ctor** `getBoundingBoxOffsetZ()`
- **ctor** `getBoundingBoxOffsetZ()`
- **ctor** `getBoundingBoxOffsetZ()`
- **ctor** `getBoxBlockIntersection()`
- **ctor** `getBoxBlockIntersection()`
- **ctor** `getBoxBlockIntersection()`
- **ctor** `getCollisionByMaterial()`
- **ctor** `getCollisionEntities()`
- **method** `CollisionModuleConfig getConfig()`  
  _public_
- **ctor** `getConfig()`
- **ctor** `getConfig()`
- **ctor** `getConfig()`
- **ctor** `getConfig()`
- **ctor** `getConfig()`
- **ctor** `getDetailCount()`
- **ctor** `getDetailCount()`
- **ctor** `getDetailCount()`
- **ctor** `getMaximumExtent()`
- **ctor** `getMinimumThickness()`
- **ctor** `getPosition()`
- **ctor** `getReference()`
- **method** `EntityStore>> getTangiableEntitySpatialComponent()`
- **ctor** `getThickness()`
- **ctor** `getWorld()`
- **ctor** `handleLoadedHitbox(box)`
- **method** `void handleLoadedHitbox(@Nonnull BlockBoundingBoxes box)`  
  _private_
- **ctor** `if(blockExtent > 1.0D)`
- **ctor** `if(thickness < 0.0D)`
- **ctor** `if(isFarDistance)`
- **ctor** `if(!isProjectile)`
- **ctor** `if(coll.blockId == Integer.MIN_VALUE)`
- **ctor** `if(numDetails <= 1)`
- **ctor** `if(!haveCollision)`
- **ctor** `if(coll.blockCanTrigger)`
- **ctor** `if(haveCollision && coll.blockCanCollide)`
- **ctor** `if(numDetails <= 1)`
- **ctor** `if(_triggerBlocks && coll.blockCanTrigger)`
- **ctor** `if(_intersections)`
- **ctor** `if(_triggerBlocks && coll.blockCanTrigger)`
- **ctor** `if(_intersections)`
- **ctor** `if(coll.blockId == Integer.MIN_VALUE)`
- **ctor** `if(numDetails <= 1)`
- **ctor** `if(coll.dumpInvalidBlocks)`
- **ctor** `isBelowMovementThreshold(v)`
- **method** `boolean isBelowMovementThreshold(@Nonnull Vector3d v)`  
  _static_
- **ctor** `isCheckingDamageBlocks()`
- **ctor** `isCheckingTriggerBlocks()`
- **ctor** `isDisjoint(code)`
- **ctor** `isDisjoint(code)`
- **ctor** `isDumpInvalidBlocks()`
- **ctor** `log("Block extents for CollisionSystem is Max=" + this.extentMax + ", Min=" + this.minimumThickness)`
- **ctor** `log(">>>>>> Start collider=[%s] + offset[%s]", collider, v)`
- **method** `void logOverlap(@Nonnull Vector3d pos, @Nonnull Box collider, @Nonnull CollisionConfig coll, @Nonnull Box hitBox, int x, int y, int z, int index, int intersectType)`  
  _static_
- **ctor** `newCollision()`
- **ctor** `offsetPosition(v)`
- **method** `void onLoadedAssetsEvent(@Nonnull LoadedAssetsEvent<String, BlockBoundingBoxes, IndexedLookupTableAssetMap<String, BlockBoundingBoxes>> event)`  
  _private_
- **ctor** `process()`
- **ctor** `processCollision(aResult, _pos, blockBox, haveCollision, 0)`
- **ctor** `processCollision(aResult, _pos, blockBox, haveCollision, i)`
- **method** `void processCollision(@Nonnull CollisionResult result, @Nonnull Vector3d pos, @Nonnull BoxBlockIntersectionEvaluator boxBlockIntersectionEvaluator, boolean haveCollision, int hitboxIndex)`  
  _static_
- **ctor** `register(LoadedAssetsEvent.class, BlockBoundingBoxes.class, this::onLoadedAssetsEvent)`
- **ctor** `reset()`
- **ctor** `reset()`
- **ctor** `reset()`
- **ctor** `setBlockData(coll)`
- **ctor** `setBox(collider, pos)`
- **ctor** `setCollisionByMaterial(invalidBlockMaterials)`
- **ctor** `setCollisionByMaterial(savedCollisionState)`
- **ctor** `setDetailBoxIndex(i)`
- **ctor** `setMove(pos, v)`
- **ctor** `setStart(pos, 0.0D)`
- **ctor** `setTouchingOverlapping(false, true)`
- **method** `void setup()`  
  _protected_
- **ctor** `setWorld(world)`
- **ctor** `setWorld(world)`
- **ctor** `setWorld(world)`
- **ctor** `setWorld(world)`
- **ctor** `super(init)`
- **method** `int validatePosition(@Nonnull World world, @Nonnull Box collider, @Nonnull Vector3d pos, @Nonnull CollisionResult result)`  
  _public_
- **method** `int validatePosition(@Nonnull World world, @Nonnull Box collider, @Nonnull Vector3d pos, int invalidBlockMaterials, T t, @Nonnull CollisionFilter<BoxBlockIntersectionEvaluator, T> predicate, @Nonnull CollisionResult result)`
- **method** `int validatePosition(@Nonnull World world, @Nonnull Box collider, @Nonnull Vector3d pos, T t, @Nonnull CollisionFilter<BoxBlockIntersectionEvaluator, T> predicate, boolean disableDamageBlocks, @Nonnull CollisionResult result)`
- **ctor** `valueOf(triggerBlocks)`
- **ctor** `valueOf(intersections)`
- **method** `new Vector2d()`
- **method** `new Vector3d()`
- **ctor** `withConfig("CollisionModule", CollisionModuleConfig.CODEC)`

