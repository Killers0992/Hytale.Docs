# builtin/deployables/DeployablesPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/deployables/DeployablesPlugin.java`

## Types

### class `DeployablesPlugin`

```java
public class DeployablesPlugin extends JavaPlugin /* */
```

#### Fields

- `DeployableComponent> deployableComponentType`
- `DeployableOwnerComponent> deployableOwnerComponentType`
- `DeployableProjectileComponent> deployableProjectileComponentType`
- `DeployableProjectileShooterComponent> deployableProjectileShooterComponentType`
- `ComponentRegistryProxy<EntityStore> entityStoreRegistry`
- `DeployablesPlugin instance`  
  _static_
- `return instance`

#### Methods / Constructors

- **method** `public DeployablesPlugin(JavaPluginInit init)`
- **method** `DeployablesPlugin get()`  
  _static_
- **method** `DeployableComponent> getDeployableComponentType()`
- **method** `DeployableOwnerComponent> getDeployableOwnerComponentType()`
- **method** `DeployableProjectileComponent> getDeployableProjectileComponentType()`
- **method** `DeployableProjectileShooterComponent> getDeployableProjectileShooterComponentType()`
- **ctor** `getEntityStoreRegistry()`
- **ctor** `register("SpawnDeployableAtHitLocation", SpawnDeployableAtHitLocationInteraction.class, SpawnDeployableAtHitLocationInteraction.CODEC)`
- **ctor** `register("SpawnDeployableFromRaycast", SpawnDeployableFromRaycastInteraction.class, SpawnDeployableFromRaycastInteraction.CODEC)`
- **ctor** `registerComponent(DeployableComponent.class, DeployableComponent::new)`
- **ctor** `registerComponent(DeployableOwnerComponent.class, DeployableOwnerComponent::new)`
- **ctor** `registerComponent(DeployableProjectileShooterComponent.class, DeployableProjectileShooterComponent::new)`
- **ctor** `registerComponent(DeployableProjectileComponent.class, DeployableProjectileComponent::new)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`

