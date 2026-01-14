# server/core/modules/entity/BlockEntitySystems$BlockEntitySetupSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/BlockEntitySystems$BlockEntitySetupSystem.java`

## Types

### class `BlockEntitySetupSystem`

```java
public class BlockEntitySetupSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `BlockEntity blockEntityComponent`
- `BlockEntity> blockEntityComponentType`
- `BoundingBox boundingBoxComponent`
- `SimplePhysicsProvider simplePhysicsProvider`

#### Methods / Constructors

- **method** `public BlockEntitySetupSystem(ComponentType<EntityStore, BlockEntity> blockEntityComponentType)`
- **ctor** `createBoundingBoxComponent()`
- **ctor** `getComponent(this.blockEntityComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(boundingBoxComponent == null)`
- **ctor** `initPhysics(boundingBoxComponent)`
- **ctor** `log("Bounding box could not be initialized properly, defaulting to 1x1x1 dimensions for Block Entity bounding box")`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `setMoveOutOfSolid(false)`

