# server/core/universe/world/storage/EntityStore$UUIDSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/EntityStore$UUIDSystem.java`

## Types

### class `UUIDSystem`

```java
public class UUIDSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `Ref<EntityStore> currentRef`
- `HytaleLogger LOGGER`  
  _final_
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `forEnclosingClass()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(currentRef != null)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`

