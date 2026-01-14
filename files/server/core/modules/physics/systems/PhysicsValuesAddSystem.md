# server/core/modules/physics/systems/PhysicsValuesAddSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/systems/PhysicsValuesAddSystem.java`

## Types

### class `PhysicsValuesAddSystem`

```java
public class PhysicsValuesAddSystem extends HolderSystem<EntityStore>
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `ModelComponent modelComponent`
- `PhysicsValues physicsValues`
- `PhysicsValues> physicsValuesComponentType`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **ctor** `ensureAndGetComponent(this.physicsValuesComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(modelComponent != null)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public PhysicsValuesAddSystem(ComponentType<EntityStore, PhysicsValues> physicsValuesComponentType)`

