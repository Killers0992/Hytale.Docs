# server/core/modules/entity/component/TransformComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/component/TransformComponent.java`

## Types

### class `TransformComponent`

```java
public class TransformComponent implements Component<EntityStore>
```

#### Fields

- `WorldChunk chunk`  
  _private_
- `Ref<ChunkStore> chunkRef`  
  _private_
- `Store<ChunkStore> chunkStore`
- `BuilderCodec<TransformComponent> CODEC`  
  _final_
- `float pitch`
- `Vector3d position`  
  _final_
- `float roll`
- `Vector3f rotation`  
  _final_
- `ModelTransform sentTransform`  
  _final_
- `ModelTransform transform`
- `TransformComponent transformComponent`
- `return transformComponent`
- `World world`
- `WorldChunk worldChunkComponent`
- `double x`
- `double y`
- `float yaw`
- `double z`

#### Methods / Constructors

- **ctor** `assign(position)`
- **ctor** `assign(rotation)`
- **ctor** `assign(position)`
- **ctor** `assign(rotation)`
- **ctor** `assign(transform.position, this.sentTransform.position)`
- **ctor** `assign(transform.bodyOrientation, this.sentTransform.bodyOrientation)`
- **ctor** `assign(transform.lookOrientation, this.sentTransform.lookOrientation)`
- **ctor** `build()`
- **method** `TransformComponent clone()`  
  _public_
- **method** `WorldChunk getChunk()`  
  _public_
- **method** `Ref<ChunkStore> getChunkRef()`  
  _public_
- **method** `TransformComponent> getComponentType()`
- **ctor** `getPitch()`
- **method** `Vector3d getPosition()`  
  _public_
- **ctor** `getRoll()`
- **method** `Vector3f getRotation()`  
  _public_
- **method** `ModelTransform getSentTransform()`  
  _public_
- **ctor** `getStore()`
- **method** `Transform getTransform()`  
  _public_
- **ctor** `getTransformComponentType()`
- **ctor** `getWorld()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getYaw()`
- **ctor** `getZ()`
- **method** `void markChunkDirty(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `markNeedsSaving()`
- **method** `void setChunkLocation(@Nullable Ref<ChunkStore> chunkRef, @Nullable WorldChunk chunk)`  
  _public_
- **ctor** `setPitch(pitch)`
- **method** `void setPosition(@Nonnull Vector3d position)`  
  _public_
- **ctor** `setRoll(roll)`
- **method** `void setRotation(@Nonnull Vector3f rotation)`  
  _public_
- **ctor** `setX(x)`
- **ctor** `setY(y)`
- **ctor** `setYaw(yaw)`
- **ctor** `setZ(z)`
- **method** `void teleportPosition(@Nonnull Vector3d position)`  
  _public_
- **method** `void teleportRotation(@Nonnull Vector3f rotation)`  
  _public_
- **method** `new Transform(this.position, this.rotation)`
- **method** `public TransformComponent(@Nonnull Vector3d position, @Nonnull Vector3f rotation)`
- **method** `new TransformComponent(this.position, this.rotation)`
- **method** `public TransformComponent()`
- **method** `new Vector3d()`
- **method** `new Vector3f()`

