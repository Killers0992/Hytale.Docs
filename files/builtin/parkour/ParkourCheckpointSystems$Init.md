# builtin/parkour/ParkourCheckpointSystems$Init.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/parkour/ParkourCheckpointSystems$Init.java`

## Types

### class `Init`

```java
public class Init extends RefSystem<EntityStore> /* */
```

#### Fields

- `ParkourCheckpoint entity`
- `ParkourCheckpoint> parkourCheckpointComponentType`
- `Query<EntityStore> query`  
  _final_
- `TransformComponent> transformComponentType`
- `UUIDComponent> uuidComponentComponentType`

#### Methods / Constructors

- **ctor** `getComponent(ref, this.parkourCheckpointComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `public Init(ComponentType<EntityStore, ParkourCheckpoint> parkourCheckpointComponentType)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

