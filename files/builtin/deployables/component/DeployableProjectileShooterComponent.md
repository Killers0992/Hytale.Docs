# builtin/deployables/component/DeployableProjectileShooterComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/deployables/component/DeployableProjectileShooterComponent.java`

## Types

### class `DeployableProjectileShooterComponent`

```java
public class DeployableProjectileShooterComponent implements Component<EntityStore>
```

#### Fields

- `Ref<EntityStore> activeTarget`  
  _protected_
- `List<Ref<EntityStore>> projectiles`  
  _final_
- `List<Ref<EntityStore>> projectilesForRemoval`  
  _final_
- `return this`

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `Ref<EntityStore> getActiveTarget()`  
  _public_
- **method** `DeployableProjectileShooterComponent> getComponentType()`
- **ctor** `getDeployableProjectileShooterComponentType()`
- **method** `List<Ref<EntityStore>> getProjectiles()`  
  _public_
- **method** `List<Ref<EntityStore>> getProjectilesForRemoval()`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `void setActiveTarget(Ref<EntityStore> target)`  
  _public_
- **method** `void spawnProjectile(Ref<EntityStore> entityRef, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull ProjectileConfig projectileConfig, @Nonnull UUID ownerUuid, @Nonnull Vector3d spawnPos, @Nonnull Vector3d direction)`  
  _public_

