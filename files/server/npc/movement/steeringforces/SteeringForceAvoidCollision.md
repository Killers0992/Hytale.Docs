# server/npc/movement/steeringforces/SteeringForceAvoidCollision.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/movement/steeringforces/SteeringForceAvoidCollision.java`

## Types

### class `SteeringForceAvoidCollision`

```java
public class SteeringForceAvoidCollision extends SteeringForceWithGroup /* */
```

#### Fields

- `boolean antiParallel`
- `Role.AvoidanceMode avoidanceMode`  
  _private_
- `boolean canSlowDown`  
  _private_
- `Vector3d colliderPosition`  
  _final_
- `double collisionTime`  
  _private_
- `boolean debug`  
  _private_
- `boolean departing`
- `Avoidance dist`
- `steering dist`
- `double distance`
- `double dot`
- `double entityRadius`
- `double falloff`  
  _private_
- `return false`
- `return false`
- `return false`
- `double l`
- `Vector3d lastSteeringDirection`  
  _final_
- `double maxDistance`  
  _private_
- `double maxTime`  
  _private_
- `Ref<EntityStore> otherReference`  
  _private_
- `boolean overlap`  
  _private_
- `Vector3d position`
- `double s`
- `double s`
- `double selfRadius`  
  _private_
- `Ref<EntityStore> selfReference`  
  _private_
- `Vector3d selfVelocity`  
  _final_
- `Avoidance slowdown`
- `int solutions`
- `double strength`  
  _private_
- `double sumRadius`
- `Vector3d tempPos`  
  _final_
- `double[] tempTime`  
  _final_
- `Vector3d tempVel`  
  _final_
- `double tempVelocity`
- `TransformComponent transformComponent`
- `return true`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `double velocity`  
  _private_
- `Velocity velocityComponent`
- `Velocity velocityComponent`
- `double velocitySquared`

#### Methods / Constructors

- **method** `void add(@Nonnull Ref<EntityStore> ref, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `assign(velocity)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(this.tempVel)`
- **ctor** `assign(position)`
- **ctor** `assign(position)`
- **ctor** `assign(selfVelocity)`
- **ctor** `assignVelocityTo(this.tempVel)`
- **ctor** `assignVelocityTo(this.selfVelocity)`
- **ctor** `clearTranslation()`
- **ctor** `collisionSphereRadius(ref, componentAccessor)`
- **method** `boolean compute(@Nonnull Steering output)`  
  _public_
- **ctor** `cross(Vector3d.UP, this.tempVel)`
- **ctor** `cross(Vector3d.RIGHT, this.tempVel)`
- **method** `Role.AvoidanceMode getAvoidanceMode()`  
  _public_
- **method** `Vector3d getLastSteeringDirection()`  
  _public_
- **ctor** `getPosition()`
- **method** `double getSelfRadius()`  
  _public_
- **method** `Vector3d getSelfVelocity()`  
  _public_
- **method** `double getStrength()`  
  _public_
- **ctor** `getUuid()`
- **ctor** `if(velocity != null)`
- **ctor** `if(radius < 0.0D)`
- **ctor** `if(velocitySquared > 0.001D)`
- **ctor** `if(this.velocity == 0.0D)`
- **ctor** `if(l > 1.0E-4D)`
- **ctor** `if(distance <= this.maxDistance)`
- **ctor** `if(this.canSlowDown)`
- **ctor** `if(this.debug)`
- **ctor** `if(this.debug)`
- **ctor** `if(this.debug)`
- **ctor** `if(this.velocity == 0.0D || this.collisionTime == 0.0D)`
- **ctor** `if(departing)`
- **ctor** `if(this.debug)`
- **ctor** `if(this.overlap)`
- **ctor** `if(this.debug)`
- **ctor** `if(this.debug && solutions > 0)`
- **ctor** `if(solutions == 0 || this.tempTime[0] < 0.0D || this.tempTime[0] > this.maxTime || this.tempTime[0] >= this.collisionTime)`
- **ctor** `if(this.debug && solutions > 0)`
- **ctor** `intersectSweptSpheresFootpoint(this.selfPosition, this.selfVelocity, this.selfRadius, this.tempPos, this.tempVel, entityRadius, Vector3d.ALL_ONES, this.tempTime)`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `log("Avoidance add: Entity %s - Moving away, ignoring", uuid)`
- **ctor** `log("Avoidance add: Overlap with %s - Stopping", uuid)`
- **ctor** `negate()`
- **ctor** `pow(distance / this.maxDistance, 1.0D / this.falloff)`
- **ctor** `pow(1.0D - distance / this.maxDistance, 1.0D / this.falloff)`
- **ctor** `rejection(this.selfVelocity, this.tempPos, this.tempVel)`
- **method** `void reset()`  
  _public_
- **ctor** `scale(this.componentSelector)`
- **ctor** `scaleTranslation(s)`
- **ctor** `scaleTranslation(1.0D - s)`
- **method** `void setAvoidanceMode(Role.AvoidanceMode avoidanceMode)`  
  _public_
- **method** `void setDebug(boolean debug)`  
  _public_
- **method** `void setFalloff(double falloff)`  
  _public_
- **ctor** `setLength(l)`
- **method** `void setMaxDistance(double distance)`  
  _public_
- **ctor** `setRadiusFromEntity(this.selfReference, componentAccessor)`
- **method** `void setRadiusFromEntity(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void setSelf(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void setSelf(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d position, @Nullable Vector3d velocity, double radius, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `setSelf(ref, position, componentAccessor)`
- **method** `void setSelfRadius(double selfRadius)`  
  _public_
- **method** `void setSelfVelocity(@Nonnull Vector3d selfVelocity)`  
  _public_
- **method** `void setStrength(double strength)`  
  _public_
- **ctor** `setVelocityFromEntity(this.selfReference, componentAccessor)`
- **method** `void setVelocityFromEntity(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `sqrt(velocitySquared)`
- **ctor** `squaredLength()`
- **ctor** `subtract(this.selfPosition)`
- **ctor** `switch(this.avoidanceMode)`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`

