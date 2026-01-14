# server/core/entity/entities/BlockEntity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/BlockEntity.java`

## Types

### class `BlockEntity`

```java
public class BlockEntity implements Component<EntityStore> /* */
```

#### Fields

- `BlockType> assetMap`
- `BlockType blockType`
- `String blockTypeKey`  
  _protected_
- `BoundingBox boundingBoxComponent`
- `return boundingBoxComponent`
- `BuilderCodec<BlockEntity> CODEC`  
  _final_
- `int DEFAULT_DESPAWN_SECONDS`  
  _final_
- `Holder<EntityStore> holder`
- `return holder`
- `boolean isBlockIdNetworkOutdated`  
  _private_
- `return null`
- `return null`
- `return null`
- `SimplePhysicsProvider simplePhysicsProvider`  
  _transient_
- `boolean temp`
- `return temp`

#### Methods / Constructors

- **method** `void addForce(float x, float y, float z)`  
  _public_
- **method** `void addForce(@Nonnull Vector3d force)`  
  _public_
- **ctor** `addVelocity(x, y, z)`
- **ctor** `apply(newBlockTypeKey)`
- **method** `Holder<EntityStore> assembleDefaultBlockEntity(@Nonnull TimeResource time, String blockTypeKey, @Nonnull Vector3d position)`  
  _static_
- **method** `public BlockEntity(String blockTypeKey)`
- **method** `new BlockEntity(this.blockTypeKey)`
- **method** `protected BlockEntity()`
- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `boolean consumeBlockIdNetworkOutdated()`  
  _public_
- **ctor** `createBoundingBoxComponent()`
- **method** `BoundingBox createBoundingBoxComponent()`  
  _public_
- **ctor** `getAsset(this.blockTypeKey)`
- **ctor** `getAssetMap()`
- **ctor** `getBlockEntityComponentType()`
- **method** `String getBlockTypeKey()`  
  _public_
- **method** `BlockEntity> getComponentType()`
- **method** `SimplePhysicsProvider getSimplePhysicsProvider()`  
  _public_
- **method** `SimplePhysicsProvider initPhysics(@Nonnull BoundingBox boundingBox)`  
  _public_
- **ctor** `newHolder()`
- **method** `void setBlockTypeKey(String blockTypeKey, @Nonnull Ref<EntityStore> ref, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `setMoveOutOfSolid(true)`
- **ctor** `setProvideCharacterCollisions(false)`
- **method** `new SimplePhysicsProvider()`
- **method** `BoundingBox updateHitbox(@Nonnull Ref<EntityStore> ref, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `updateHitbox(ref, commandBuffer)`

