# server/core/modules/entity/system/ModelSystems$ModelSpawned.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/ModelSystems$ModelSpawned.java`

## Types

### class `ModelSpawned`

```java
public class ModelSpawned extends HolderSystem<EntityStore> /* */
```

#### Fields

- `BoundingBox boundingBox`
- `BoundingBox> boundingBoxComponentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Model model`
- `Box modelBoundingBox`
- `ModelComponent> modelComponentType`

#### Methods / Constructors

- **method** `new BoundingBox()`
- **ctor** `getBoundingBox()`
- **ctor** `getComponent(this.boundingBoxComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getModel()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(modelBoundingBox == null)`
- **ctor** `if(boundingBox == null)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `setBoundingBox(modelBoundingBox)`

