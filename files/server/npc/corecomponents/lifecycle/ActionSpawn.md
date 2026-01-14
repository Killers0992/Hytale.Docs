# server/npc/corecomponents/lifecycle/ActionSpawn.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/lifecycle/ActionSpawn.java`

## Types

### class `ActionSpawn`

```java
public class ActionSpawn extends ActionBase /* */
```

#### Fields

- `double acceleration`
- `Vector3f bodyRotation`
- `int[] countRange`
- `double[] delayRange`
- `double distance`
- `double distance`
- `double[] distanceRange`
- `double endVelocity`
- `float eyeHeight`
- `return false`
- `return false`
- `return false`
- `return false`
- `boolean fanOut`  
  _final_
- `String flock`  
  _final_
- `FlockAsset flockDefinition`
- `Ref<EntityStore> flockReference`
- `MotionControllerFly flyController`
- `double gravity`
- `float heading`
- `double height`
- `boolean joinFlock`  
  _final_
- `String kind`  
  _final_
- `boolean launchAtTarget`  
  _final_
- `Vector3d launchDirection`  
  _final_
- `int maxCount`  
  _final_
- `double maxDelay`  
  _final_
- `double maxDistance`  
  _final_
- `int maxTries`  
  _protected_
- `int minCount`  
  _final_
- `double minDelay`  
  _final_
- `double minDistance`  
  _final_
- `ModelComponent modelComponent`
- `MotionController motionController`
- `NPCEntity npcComponent`
- `NPCEntity> npcPair`
- `Ref<EntityStore> parent`  
  _protected_
- `NPCEntity parentNpcComponent`
- `NPCEntity parentNpcComponent`
- `float[] pitch`  
  _final_
- `boolean pitchHigh`  
  _final_
- `Vector3d position`  
  _final_
- `Vector3d position`
- `Vector3d position`
- `Role role`
- `Builder<Role> roleBuilder`
- `Builder<Role> roleBuilder`
- `int roleIndex`  
  _final_
- `Vector3f rotation`  
  _final_
- `float spawnAngle`  
  _final_
- `double spawnDelay`  
  _protected_
- `float spawnDirection`  
  _final_
- `SpawningContext spawningContext`
- `SpawningContext spawningContext`
- `int spawnsLeft`  
  _protected_
- `String spawnState`  
  _final_
- `String spawnSubState`  
  _final_
- `double spread`  
  _final_
- `Vector3d targetPosition`  
  _final_
- `double throwSpeed`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `double v0`
- `World world`
- `float yaw`
- `float yaw0`  
  _protected_
- `float yawIncrement`  
  _protected_

#### Methods / Constructors

- **method** `public ActionSpawn(@Nonnull BuilderActionSpawn builderActionSpawn, @Nonnull BuilderSupport builderSupport)`
- **ctor** `addDeferredAction(this::deferredSpawning)`
- **ctor** `assign(spawningContext.xSpawn, spawningContext.ySpawn, spawningContext.zSpawn)`
- **ctor** `assign(bodyRotation)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean deferredSpawning(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `distanceTo(this.targetPosition)`
- **ctor** `ensurePossibleThrowSpeed(distance, height, gravity, 1.0D)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `forceVelocity(this.launchDirection, null, false)`
- **ctor** `forceVelocity(this.launchDirection, null, true)`
- **ctor** `getActiveMotionController()`
- **ctor** `getCountRange(builderSupport)`
- **ctor** `getDampingDeceleration()`
- **ctor** `getDelayRange(builderSupport)`
- **ctor** `getDistanceRange(builderSupport)`
- **ctor** `getFlock(builderSupport)`
- **ctor** `getIndex(this.kind)`
- **ctor** `getKind(builderSupport)`
- **ctor** `getMinSpeedAfterForceSquared()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getRole()`
- **ctor** `getRotation()`
- **ctor** `getSpawnAngle(builderSupport)`
- **ctor** `getSpawnDirection(builderSupport)`
- **ctor** `getSpawnState(builderSupport)`
- **ctor** `getSpawnSubState(builderSupport)`
- **ctor** `getSpread(builderSupport)`
- **ctor** `getWorld()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **ctor** `headingFromDirection(this.launchDirection.x, this.launchDirection.z)`
- **ctor** `if(this.spawnsLeft == 0)`
- **ctor** `if(this.launchAtTarget)`
- **method** `else if(this.fanOut)`
- **ctor** `if(this.spawnsLeft == 1)`
- **ctor** `if(--this.maxTries == 0)`
- **ctor** `if(this.launchAtTarget)`
- **ctor** `if(this.spawnState != null)`
- **ctor** `if(flockReference == null)`
- **ctor** `if(this.spread > 0.0D)`
- **ctor** `if(motionController instanceof MotionControllerFly)`
- **ctor** `if(this.spawnDelay > 0.0D)`
- **ctor** `if(this.maxTries <= 0)`
- **ctor** `isFanOut(builderSupport)`
- **ctor** `isJoinFlock(builderSupport)`
- **ctor** `isLaunchAtTarget(builderSupport)`
- **ctor** `isPitchHigh(builderSupport)`
- **ctor** `join(this.parent, flockReference, store)`
- **ctor** `join(targetRef, flockReference, store)`
- **ctor** `joinFlock(ref, store)`
- **method** `void joinFlock(@Nonnull Ref<EntityStore> targetRef, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `launchAtTarget(ref, store)`
- **method** `void launchAtTarget(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `newModel()`
- **ctor** `normalize()`
- **ctor** `normalize()`
- **method** `void postSpawn(@Nonnull NPCEntity npcComponent, @Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `providePosition(this.targetPosition)`
- **ctor** `queueNewSpawn(ref, store)`
- **ctor** `randomRange(this.minCount, this.maxCount)`
- **ctor** `randomRange(this.minDelay, this.maxDelay)`
- **ctor** `randomRange(this.minDistance, this.maxDistance)`
- **ctor** `randomRange(0.0F, this.spawnAngle)`
- **ctor** `randomRange(this.minDelay, this.maxDelay)`
- **ctor** `return(this.spawnsLeft == 0)`
- **ctor** `scale(v0)`
- **ctor** `scale(throwSpeed)`
- **ctor** `setOnce()`
- **method** `new SpawningContext()`
- **method** `new SpawningContext()`
- **ctor** `sqrt(endVelocity - 2.0D * acceleration * distance)`
- **ctor** `tryGetCachedValidRole(this.roleIndex)`
- **ctor** `tryGetCachedValidRole(this.roleIndex)`
- **method** `boolean trySpawn(@Nonnull Ref<EntityStore> ref, @Nonnull SpawningContext spawningContext, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3f()`
- **ctor** `while(this.spawnsLeft > 0)`
- **ctor** `while(true)`

