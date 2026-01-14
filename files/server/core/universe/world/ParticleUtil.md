# server/core/universe/world/ParticleUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/ParticleUtil.java`

## Types

### class `ParticleUtil`

```java
public class ParticleUtil
```

#### Fields

- `double DEFAULT_PARTICLE_DISTANCE`  
  _final_
- `Vector3d offset`
- `SpawnParticleSystem packet`
- `PlayerRef playerRefComponent`
- `PlayerRef> playerRefComponentType`
- `ObjectList<Ref<EntityStore>> playerRefs`
- `EntityStore> playerSpatialResource`
- `Vector3f positionOffset`
- `Direction rotation`
- `Direction rotationOffset`
- `String systemId`

#### Methods / Constructors

- **method** `new Direction(rotationYaw, rotationPitch, rotationRoll)`
- **ctor** `for(WorldParticle particle : particles)`
- **ctor** `for(Ref<EntityStore> playerRef : playerRefs)`
- **ctor** `getComponent(playerRef, playerRefComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getPositionOffset()`
- **ctor** `getRotationOffset()`
- **ctor** `getSystemId()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `if(positionOffset != null)`
- **ctor** `if(rotationOffset != null)`
- **ctor** `if(systemId != null)`
- **ctor** `if(rotationYaw != 0.0F || rotationPitch != 0.0F || rotationRoll != 0.0F)`
- **ctor** `rotateX(pitch)`
- **ctor** `rotateY(yaw)`
- **ctor** `rotateZ(roll)`
- **method** `void spawnParticleEffect(@Nonnull String name, @Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void spawnParticleEffect(@Nonnull String name, @Nonnull Vector3d position, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void spawnParticleEffect(@Nonnull String name, @Nonnull Vector3d position, @Nullable Ref<EntityStore> sourceRef, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void spawnParticleEffect(@Nonnull String name, @Nonnull Vector3d position, @Nonnull Vector3f rotation, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void spawnParticleEffect(@Nonnull String name, @Nonnull Vector3d position, @Nonnull Vector3f rotation, @Nullable Ref<EntityStore> sourceRef, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void spawnParticleEffect(String name, @Nonnull Vector3d position, float yaw, float pitch, float roll, @Nullable Ref<EntityStore> sourceRef, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void spawnParticleEffect(@Nonnull String name, @Nonnull Vector3d position, float yaw, float pitch, float roll, float scale, @Nonnull Color color, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void spawnParticleEffect(@Nonnull WorldParticle particles, @Nonnull Vector3d position, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void spawnParticleEffect(@Nonnull WorldParticle particles, @Nonnull Vector3d position, @Nullable Ref<EntityStore> sourceRef, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `spawnParticleEffect(particles, position, 0.0F, 0.0F, 0.0F, sourceRef, playerRefs, componentAccessor)`
- **ctor** `spawnParticleEffect(particle, position, sourceRef, playerRefs, componentAccessor)`
- **method** `void spawnParticleEffect(@Nonnull WorldParticle particles, @Nonnull Vector3d position, float yaw, float pitch, float roll, @Nullable Ref<EntityStore> sourceRef, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void spawnParticleEffect(@Nonnull String name, double x, double y, double z, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `spawnParticleEffect(name, x, y, z, null, playerRefs, componentAccessor)`
- **method** `void spawnParticleEffect(@Nonnull String name, double x, double y, double z, @Nullable Ref<EntityStore> sourceRef, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `spawnParticleEffect(name, x, y, z, 0.0F, 0.0F, 0.0F, 1.0F, null, sourceRef, playerRefs, componentAccessor)`
- **method** `void spawnParticleEffect(@Nonnull String name, double x, double y, double z, float rotationYaw, float rotationPitch, float rotationRoll, @Nullable Ref<EntityStore> sourceRef, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `spawnParticleEffect(name, x, y, z, rotationYaw, rotationPitch, rotationRoll, 1.0F, null, sourceRef, playerRefs, componentAccessor)`
- **method** `void spawnParticleEffect(@Nonnull String name, double x, double y, double z, float rotationYaw, float rotationPitch, float rotationRoll, float scale, @Nullable Color color, @Nullable Ref<EntityStore> sourceRef, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void spawnParticleEffects(@Nonnull WorldParticle[] particles, @Nonnull Vector3d position, @Nullable Ref<EntityStore> sourceRef, @Nonnull List<Ref<EntityStore>> playerRefs, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `toRadians(rotationOffset.yaw)`
- **ctor** `toRadians(rotationOffset.pitch)`
- **ctor** `toRadians(rotationOffset.roll)`
- **method** `new Vector3d(positionOffset.x, positionOffset.y, positionOffset.z)`

