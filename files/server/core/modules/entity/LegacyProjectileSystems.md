# server/core/modules/entity/LegacyProjectileSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/LegacyProjectileSystems.java`

## Types

### class `LegacyProjectileSystems`

```java
public class LegacyProjectileSystems
```

#### Fields

- `Archetype<EntityStore> archetype`  
  _final_
- `BoundingBox boundingBox`
- `BoundingBox boundingBox`
- `BoundingBox> boundingBoxComponentType`
- `HytaleLogger LOGGER`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `Model model`
- `ModelAsset modelAsset`
- `ProjectileComponent> PROJECTILE_COMPONENT_TYPE`
- `ProjectileComponent> PROJECTILE_COMPONENT_TYPE`
- `Projectile projectileAsset`
- `ProjectileComponent projectileComponent`
- `ProjectileComponent projectileComponent`
- `ProjectileComponent projectileComponent`
- `ProjectileComponent> projectileComponentType`
- `Ref<EntityStore> ref`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `Velocity velocityComponent`
- `Velocity> velocityComponentType`
- `World world`

#### Methods / Constructors

- **ctor** `catch(Throwable throwable)`
- **ctor** `createUnitScaleModel(modelAsset)`
- **ctor** `forEnclosingClass()`
- **ctor** `forEnclosingClass()`
- **ctor** `getComponent(ref, PROJECTILE_COMPONENT_TYPE)`
- **ctor** `getComponent(PROJECTILE_COMPONENT_TYPE)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.projectileComponentType)`
- **ctor** `getComponent(index, this.velocityComponentType)`
- **ctor** `getComponent(index, this.boundingBoxComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getProjectile()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getWorld()`
- **ctor** `if(modelAsset != null)`
- **ctor** `if(projectileAsset != null)`
- **ctor** `initialize()`
- **ctor** `initializePhysics(boundingBox)`
- **ctor** `log("Removing projectile entity %s as it failed to initialize correctly!", ref)`
- **ctor** `log("Exception while ticking entity! Removing!! %s", projectileComponent)`
- **ctor** `of(new ComponentType[] { projectileComponentType, transformComponentType, velocityComponentType, boundingBoxComponentType })`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdded(@NonNullDecl Ref<EntityStore> ref, @NonNullDecl AddReason reason, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@NonNullDecl Ref<EntityStore> ref, @NonNullDecl RemoveReason reason, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickingSystem(@Nonnull ComponentType<EntityStore, ProjectileComponent> projectileComponentType, @Nonnull ComponentType<EntityStore, TransformComponent> transformComponentType, @Nonnull ComponentType<EntityStore, Velocity> velocityComponentType, @Nonnull ComponentType<EntityStore, BoundingBox> boundingBoxComponentType)`

### class `OnAddRefSystem`

```java
static class OnAddRefSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `ProjectileComponent> PROJECTILE_COMPONENT_TYPE`
- `ProjectileComponent projectileComponent`

#### Methods / Constructors

- **ctor** `getComponent(ref, PROJECTILE_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `log("Removing projectile entity %s as it failed to initialize correctly!", ref)`
- **method** `void onEntityAdded(@NonNullDecl Ref<EntityStore> ref, @NonNullDecl AddReason reason, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@NonNullDecl Ref<EntityStore> ref, @NonNullDecl RemoveReason reason, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`

### class `OnAddHolderSystem`

```java
static class OnAddHolderSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `BoundingBox boundingBox`
- `Model model`
- `ModelAsset modelAsset`
- `ProjectileComponent> PROJECTILE_COMPONENT_TYPE`
- `Projectile projectileAsset`
- `ProjectileComponent projectileComponent`

#### Methods / Constructors

- **ctor** `createUnitScaleModel(modelAsset)`
- **ctor** `getComponent(PROJECTILE_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getProjectile()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(modelAsset != null)`
- **ctor** `if(projectileAsset != null)`
- **ctor** `initialize()`
- **ctor** `initializePhysics(boundingBox)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `TickingSystem`

```java
static class TickingSystem extends EntityTickingSystem<EntityStore> /* */ implements DisableProcessingAssert /* */ implements DisableProcessingAssert /* */
```

#### Fields

- `Archetype<EntityStore> archetype`  
  _final_
- `BoundingBox boundingBox`
- `BoundingBox> boundingBoxComponentType`
- `HytaleLogger LOGGER`  
  _final_
- `ProjectileComponent projectileComponent`
- `ProjectileComponent> projectileComponentType`
- `Ref<EntityStore> ref`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `Velocity velocityComponent`
- `Velocity> velocityComponentType`
- `World world`

#### Methods / Constructors

- **ctor** `catch(Throwable throwable)`
- **ctor** `forEnclosingClass()`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.projectileComponentType)`
- **ctor** `getComponent(index, this.velocityComponentType)`
- **ctor** `getComponent(index, this.boundingBoxComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getWorld()`
- **ctor** `log("Exception while ticking entity! Removing!! %s", projectileComponent)`
- **ctor** `of(new ComponentType[] { projectileComponentType, transformComponentType, velocityComponentType, boundingBoxComponentType })`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickingSystem(@Nonnull ComponentType<EntityStore, ProjectileComponent> projectileComponentType, @Nonnull ComponentType<EntityStore, TransformComponent> transformComponentType, @Nonnull ComponentType<EntityStore, Velocity> velocityComponentType, @Nonnull ComponentType<EntityStore, BoundingBox> boundingBoxComponentType)`

