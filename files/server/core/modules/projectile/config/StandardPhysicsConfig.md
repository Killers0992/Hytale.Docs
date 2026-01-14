# server/core/modules/projectile/config/StandardPhysicsConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/projectile/config/StandardPhysicsConfig.java`

## Types

### class `StandardPhysicsConfig`

```java
public class StandardPhysicsConfig implements PhysicsConfig /* */
```

#### Fields

- `boolean allowRolling`  
  _protected_
- `int bounceCount`  
  _protected_
- `double bounceLimit`  
  _protected_
- `double bounciness`  
  _protected_
- `BoundingBox boundingBoxComponent`
- `BuilderCodec<StandardPhysicsConfig> CODEC`  
  _final_
- `boolean computePitch`  
  _protected_
- `boolean computeYaw`  
  _protected_
- `UUID creatorUUID`
- `StandardPhysicsConfig DEFAULT`  
  _final_
- `double density`  
  _protected_
- `double densityAir`  
  _protected_
- `double densityWater`  
  _protected_
- `double gravity`  
  _protected_
- `double HIT_WATER_IMPULSE_LOSS`  
  _final_
- `double hitWaterImpulseLoss`  
  _protected_
- `double moveOutOfSolidSpeed`  
  _protected_
- `PhysicsConfig packet`
- `return packet`
- `double rollingFrictionFactor`  
  _protected_
- `float rollingSpeed`  
  _protected_
- `double ROTATION_FORCE`  
  _final_
- `double rotationForce`  
  _protected_
- `RotationMode rotationMode`  
  _protected_
- `float SPEED_ROTATION_FACTOR`  
  _final_
- `float speedRotationFactor`  
  _protected_
- `boolean sticksVertically`  
  _protected_
- `double SWIMMING_DAMPING_FACTOR`  
  _final_
- `double swimmingDampingFactor`  
  _protected_
- `double terminalVelocityAir`  
  _protected_
- `double terminalVelocityWater`  
  _protected_
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **method** `void apply(@Nonnull Holder<EntityStore> holder, @Nullable Ref<EntityStore> creatorRef, @Nonnull Vector3d velocity, @Nonnull ComponentAccessor<EntityStore> componentAccessor, boolean predicted)`  
  _public_
- **ctor** `build()`
- **method** `int getBounceCount()`  
  _public_
- **method** `double getBounceLimit()`  
  _public_
- **method** `double getBounciness()`  
  _public_
- **method** `double getGravity()`  
  _public_
- **method** `double getHitWaterImpulseLoss()`  
  _public_
- **method** `double getRollingFrictionFactor()`  
  _public_
- **method** `double getSwimmingDampingFactor()`  
  _public_
- **ctor** `getUuid()`
- **ctor** `if(creatorRef != null)`
- **method** `boolean isAllowRolling()`  
  _public_
- **method** `boolean isSticksVertically()`  
  _public_
- **method** `new PhysicsConfig()`
- **method** `new StandardPhysicsConfig()`
- **method** `PhysicsConfig toPacket()`  
  _public_

