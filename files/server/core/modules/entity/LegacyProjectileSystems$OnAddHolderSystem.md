# server/core/modules/entity/LegacyProjectileSystems$OnAddHolderSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/LegacyProjectileSystems$OnAddHolderSystem.java`

## Types

### class `OnAddHolderSystem`

```java
public class OnAddHolderSystem extends HolderSystem<EntityStore> /* */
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

