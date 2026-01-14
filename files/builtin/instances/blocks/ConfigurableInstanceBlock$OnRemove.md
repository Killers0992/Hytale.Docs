# builtin/instances/blocks/ConfigurableInstanceBlock$OnRemove.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/blocks/ConfigurableInstanceBlock$OnRemove.java`

## Types

### class `OnRemove`

```java
public class OnRemove extends RefSystem<ChunkStore> /* */
```

#### Fields

- `ConfigurableInstanceBlock instance`

#### Methods / Constructors

- **ctor** `get()`
- **ctor** `getComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `if(instance.worldUUID != null)`
- **method** `else if(instance.worldFuture != null)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `safeRemoveInstance(instance.worldUUID)`
- **ctor** `thenAccept(world -> { /* */ InstancesPlugin.get()`

