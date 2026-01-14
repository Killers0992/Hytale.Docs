# builtin/mounts/interactions/SpawnMinecartInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/interactions/SpawnMinecartInteraction.java`

## Types

### class `SpawnMinecartInteraction`

```java
public class SpawnMinecartInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `BlockType block`
- `int blockRotation`
- `BlockBoundingBoxes.RotatedVariantBoxes bounding`
- `String> cartInteractions`
- `WorldChunk chunk`
- `BuilderCodec<SpawnMinecartInteraction> CODEC`  
  _final_
- `Vector3d dir`
- `double distance`
- `Vector3d facingDir`
- `HeadRotation headRotation`
- `Holder<EntityStore> holder`
- `int index`
- `double maxLength`
- `Model model`
- `ModelAsset modelAsset`
- `String modelId`  
  _private_
- `float newPitch`
- `float newYaw`
- `double ox`
- `RailPoint p`
- `RailPoint p2`
- `Vector3d point`
- `Vector3d point2`
- `double pointDist`
- `Vector3d pointOnLine`
- `RailPoint[] points`
- `RailConfig railConfig`
- `Ref<EntityStore> ref`
- `Vector3f rotation`
- `double smallestDistance`
- `Vector3d targetPosition`
- `Vector3d toPoint`

#### Methods / Constructors

- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `void alignToRail(@Nonnull Vector3i targetBlock, @Nonnull Vector3d target, @Nonnull Vector3f rotation, float yaw, @Nonnull RailConfig config)`  
  _static_
- **ctor** `asin(dir.y)`
- **ctor** `assign(yaw, 0.0D)`
- **ctor** `assign(ox, oy, oz)`
- **ctor** `build()`
- **ctor** `clone()`
- **ctor** `createRandomScaleModel(modelAsset)`
- **ctor** `distanceSquaredTo(target)`
- **ctor** `dot(toPoint)`
- **ctor** `emptyMap()`
- **ctor** `for(int index = 0; index < points.length - 1; index++)`
- **ctor** `get(blockRotation)`
- **ctor** `getAsset(this.modelId)`
- **ctor** `getBlockType(targetBlock)`
- **ctor** `getEntity()`
- **ctor** `getRailConfig(blockRotation)`
- **ctor** `getRotationIndex(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `if(headRotation != null)`
- **ctor** `if(railConfig != null)`
- **ctor** `if(modelAsset == null)`
- **ctor** `if(pointDist >= 0.0D && pointDist <= 0.800000011920929D && pointDist < smallestDistance)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `length()`
- **ctor** `newHolder()`
- **ctor** `normalize()`
- **ctor** `scale(-1.0D)`
- **ctor** `setPitch(newPitch)`
- **ctor** `setYaw(newYaw)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **ctor** `subtract(point)`
- **ctor** `subtract(point)`
- **ctor** `toVector3d()`
- **method** `new Vector3d()`
- **method** `new Vector3f()`

