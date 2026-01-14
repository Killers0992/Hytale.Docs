# server/core/modules/entity/system/EntitySystems$ClearMarker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/EntitySystems$ClearMarker.java`

## Types

### class `ClearMarker`

```java
abstract class ClearMarker extends Component<EntityStore>> /* */ extends RefSystem<EntityStore> /* */
```

#### Fields

- `T> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_

#### Methods / Constructors

- **method** `public ClearMarker(@Nonnull ComponentType<EntityStore, T> componentType, @Nonnull SystemGroup<EntityStore> preGroup)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeComponent(ref, this.componentType)`

