# server/core/modules/projectile/ProjectileModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/projectile/ProjectileModule.java`

## Types

### class `ProjectileModule`

```java
public class ProjectileModule extends JavaPlugin
```

#### Fields

- `AudioComponent audioComponent`
- `InteractionChain chain`
- `InteractionContext context`
- `Entity entity`
- `ComponentRegistryProxy<EntityStore> entityStoreRegistry`
- `Holder<EntityStore> holder`
- `ProjectileModule instance`  
  _static_
- `return instance`
- `InteractionManager interactionManagerComponent`
- `int launchWorldSoundEventIndex`
- `LivingEntity livingEntity`
- `PluginManifest MANIFEST`  
  _final_
- `Message MESSAGE_GENERAL_UNKNOWN`  
  _final_
- `Model model`
- `Vector3d offset`
- `PredictedProjectile> predictedProjectileComponentType`
- `Projectile> projectileComponentType`
- `Ref<EntityStore> projectileRef`
- `return projectileRef`
- `int projectileSoundEventIndex`
- `RootInteraction rootInteraction`
- `String rootInteractionId`
- `Vector3f rotation`
- `Direction rotationOffset`
- `StandardPhysicsProvider> standardPhysicsProviderComponentType`

#### Methods / Constructors

- **ctor** `add(rotationOffset.pitch, rotationOffset.yaw, rotationOffset.roll)`
- **ctor** `add(offset)`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `addSound(projectileSoundEventIndex)`
- **method** `new AudioComponent()`
- **ctor** `build()`
- **ctor** `forProxyEntity(interactionManagerComponent, livingEntity, ref)`
- **method** `ProjectileModule get()`  
  _static_
- **ctor** `getEntityStoreRegistry()`
- **ctor** `getLaunchWorldSoundEventIndex()`
- **ctor** `getModel()`
- **method** `PredictedProjectile> getPredictedProjectileComponentType()`
- **method** `Projectile> getProjectileComponentType()`
- **ctor** `getProjectileSoundEventIndex()`
- **ctor** `getRootInteractionId(InteractionType.ProjectileSpawn)`
- **ctor** `getRootInteractionOrUnknown(rootInteractionId)`
- **ctor** `getSpawnRotationOffset()`
- **method** `StandardPhysicsProvider> getStandardPhysicsProviderComponentType()`
- **ctor** `if(predictionId != null)`
- **ctor** `if(predictionId != null)`
- **ctor** `if(launchWorldSoundEventIndex != 0)`
- **ctor** `if(projectileSoundEventIndex != 0)`
- **ctor** `if(interactionManagerComponent == null)`
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(rootInteractionId == null)`
- **ctor** `if(rootInteraction == null)`
- **ctor** `initChain(InteractionType.ProjectileSpawn, context, rootInteraction, true)`
- **ctor** `newHolder()`
- **method** `void onProjectileSpawnInteraction(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> creatorRef, @Nonnull Store<EntityStore> store)`  
  _static_
- **method** `public ProjectileModule(@Nonnull JavaPluginInit init)`
- **ctor** `queueExecuteChain(chain)`
- **ctor** `register("Projectile", ProjectileInteraction.class, ProjectileInteraction.CODEC)`
- **ctor** `registerComponent(Projectile.class, "IsProjectile", Projectile.CODEC)`
- **method** `void setup()`  
  _protected_
- **method** `Ref<EntityStore> spawnProjectile(Ref<EntityStore> creatorRef, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull ProjectileConfig config, @Nonnull Vector3d position, @Nonnull Vector3d direction)`  
  _public_
- **method** `Ref<EntityStore> spawnProjectile(@Nullable UUID predictionId, Ref<EntityStore> creatorRef, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull ProjectileConfig config, @Nonnull Vector3d position, @Nonnull Vector3d direction)`  
  _public_
- **ctor** `super(init)`
- **ctor** `translation("server.general.unknown")`
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`
- **method** `new Vector3f()`

