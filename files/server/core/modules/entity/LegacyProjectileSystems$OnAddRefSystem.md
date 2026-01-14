# server/core/modules/entity/LegacyProjectileSystems$OnAddRefSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/LegacyProjectileSystems$OnAddRefSystem.java`

## Types

### class `OnAddRefSystem`

```java
public class OnAddRefSystem extends RefSystem<EntityStore> /* */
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

