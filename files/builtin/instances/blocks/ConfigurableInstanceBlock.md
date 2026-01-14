# builtin/instances/blocks/ConfigurableInstanceBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/blocks/ConfigurableInstanceBlock.java`

## Types

### class `ConfigurableInstanceBlock`

```java
public class ConfigurableInstanceBlock implements Component<ChunkStore>
```

#### Fields

- `boolean closeOnRemove`  
  _protected_
- `BuilderCodec<ConfigurableInstanceBlock> CODEC`  
  _final_
- `ConfigurableInstanceBlock instance`
- `String instanceKey`  
  _private_
- `String instanceName`  
  _private_
- `boolean personalReturnPoint`  
  _private_
- `Vector3d positionOffset`  
  _private_
- `double removeBlockAfter`  
  _private_
- `Vector3f rotation`  
  _private_
- `CompletableFuture<World> worldFuture`  
  _protected_
- `UUID worldUUID`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `public ConfigurableInstanceBlock(UUID worldUUID, boolean closeOnRemove, String instanceName, String instanceKey, @Nullable Vector3d positionOffset, @Nullable Vector3f rotation, boolean personalReturnPoint, double removeBlockAfter)`
- **method** `new ConfigurableInstanceBlock(this.worldUUID, this.closeOnRemove, this.instanceName, this.instanceKey, this.positionOffset, this.rotation, this.personalReturnPoint, this.removeBlockAfter)`
- **method** `public ConfigurableInstanceBlock()`
- **ctor** `get()`
- **method** `ConfigurableInstanceBlock> getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getConfigurableInstanceBlockComponentType()`
- **method** `String getInstanceKey()`  
  _public_
- **method** `String getInstanceName()`  
  _public_
- **method** `Vector3d getPositionOffset()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `double getRemoveBlockAfter()`  
  _public_
- **method** `Vector3f getRotation()`  
  _public_
- **method** `CompletableFuture<World> getWorldFuture()`  
  _public_
- **method** `UUID getWorldUUID()`  
  _public_
- **ctor** `if(instance.worldUUID != null)`
- **method** `else if(instance.worldFuture != null)`
- **method** `boolean isCloseOnRemove()`  
  _public_
- **method** `boolean isPersonalReturnPoint()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `safeRemoveInstance(instance.worldUUID)`
- **method** `void setCloseOnRemove(boolean closeOnRemove)`  
  _public_
- **method** `void setInstanceKey(@Nonnull String instanceKey)`  
  _public_
- **method** `void setInstanceName(@Nonnull String instanceName)`  
  _public_
- **method** `void setPersonalReturnPoint(boolean personalReturnPoint)`  
  _public_
- **method** `void setPositionOffset(@Nullable Vector3d positionOffset)`  
  _public_
- **method** `void setRemoveBlockAfter(double removeBlockAfter)`  
  _public_
- **method** `void setRotation(@Nullable Vector3f rotation)`  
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

