# server/npc/corecomponents/world/ActionPlaceBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/ActionPlaceBlock.java`

## Types

### class `ActionPlaceBlock`

```java
public class ActionPlaceBlock extends ActionBase
```

#### Fields

- `boolean allowEmptyMaterials`  
  _final_
- `String blockToPlace`
- `BoundingBox> BOUNDING_BOX_COMPONENT_TYPE`
- `WorldChunk chunk`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `BoundingBox hitBox`
- `double maxDistance`
- `BlockType placedBlockType`
- `double range`  
  _final_
- `Vector3d target`  
  _final_
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `World world`
- `World world`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **method** `public ActionPlaceBlock(@Nonnull BuilderActionPlaceBlock builder, @Nonnull BuilderSupport support)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `canPlaceBlock(world, placedBlockType, 0, this.allowEmptyMaterials, x, y, z)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getAsset(blockToPlace)`
- **ctor** `getBlockToPlace()`
- **ctor** `getComponent(ref, BOUNDING_BOX_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getMaximumExtent()`
- **ctor** `getRange(support)`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(hitBox != null)`
- **ctor** `isAllowEmptyMaterials(support)`
- **ctor** `providePosition(this.target)`
- **method** `new Vector3d()`

