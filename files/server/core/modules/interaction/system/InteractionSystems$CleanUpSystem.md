# server/core/modules/interaction/system/InteractionSystems$CleanUpSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/system/InteractionSystems$CleanUpSystem.java`

## Types

### class `CleanUpSystem`

```java
public class CleanUpSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `InteractionManager> interactionComponentType`
- `InteractionManager interactionManager`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `getComponent(ref, this.interactionComponentType)`
- **ctor** `getInteractionManagerComponent()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

