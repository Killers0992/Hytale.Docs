# builtin/instances/blocks/InstanceBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/blocks/InstanceBlock.java`

## Types

### class `InstanceBlock`

```java
public class InstanceBlock implements Component<ChunkStore>
```

#### Fields

- `boolean closeOnRemove`  
  _protected_
- `BuilderCodec<InstanceBlock> CODEC`  
  _final_
- `InstanceBlock instance`
- `CompletableFuture<World> worldFuture`  
  _protected_
- `UUID worldUUID`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `get()`
- **method** `InstanceBlock> getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getInstanceBlockComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `CompletableFuture<World> getWorldFuture()`  
  _public_
- **method** `UUID getWorldUUID()`  
  _public_
- **ctor** `if(instance.worldUUID != null)`
- **method** `else if(instance.worldFuture != null)`
- **method** `public InstanceBlock(UUID worldUUID, boolean closeOnRemove)`
- **method** `new InstanceBlock(this.worldUUID, this.closeOnRemove)`
- **method** `public InstanceBlock()`
- **method** `boolean isCloseOnRemove()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `safeRemoveInstance(instance.worldUUID)`
- **method** `void setCloseOnRemove(boolean closeOnRemove)`  
  _public_
- **method** `void setWorldFuture(CompletableFuture<World> worldFuture)`  
  _public_
- **method** `void setWorldUUID(UUID worldUUID)`  
  _public_
- **ctor** `thenAccept(world -> { /* */ InstancesPlugin.get()`

### class `OnRemove`

```java
static class OnRemove extends RefSystem<ChunkStore> /* */
```

#### Fields

- `InstanceBlock instance`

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

