# server/core/modules/interaction/interaction/config/selector/Selector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/selector/Selector.java`

## Types

### interface `Selector`

```java
public interface Selector
```

#### Fields

- `Vector3d attackerPosition`
- `EntityStore> entitySpatialResource`
- `EntityStore> itemSpatialResource`
- `Model model`
- `Model model`
- `ModelComponent modelComponent`
- `ModelComponent modelComponent`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `EntityStore> playerSpatialResource`
- `Vector3d position`
- `Vector3d position`
- `Ref<EntityStore> ref`
- `ObjectList<Ref<EntityStore>> results`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `int x`
- `int xEnd`
- `< xEnd`
- `int xStart`
- `int y`
- `int yEnd`
- `< yEnd`
- `int yStart`
- `int z`
- `int zEnd`
- `< zEnd`
- `int zStart`

#### Methods / Constructors

- **ctor** `accept(x, y, z)`
- **ctor** `accept(ref)`
- **method** `new AssertionError()`
- **method** `new AssertionError()`
- **method** `new AssertionError()`
- **method** `new AssertionError()`
- **ctor** `floor(xPos - range)`
- **ctor** `floor(yPos - range)`
- **ctor** `floor(zPos - range)`
- **ctor** `floor(xPos + range)`
- **ctor** `floor(yPos + range)`
- **ctor** `floor(zPos + range)`
- **ctor** `for(int x = xStart; x < xEnd; x++)`
- **ctor** `for(int y = yStart; y < yEnd; y++)`
- **ctor** `for(int z = zStart; z < zEnd; z++)`
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = results.iterator()`
- **ctor** `getModel()`
- **ctor** `getModel()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `hasNext()`
- **ctor** `if(null.$assertionsDisabled)`
- **ctor** `next()`
- **method** `void selectNearbyBlocks(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Ref<EntityStore> attackerRef, double range, @Nonnull TriIntConsumer consumer)`  
  _static_
- **method** `void selectNearbyBlocks(@Nonnull Vector3d position, double range, @Nonnull TriIntConsumer consumer)`  
  _static_
- **ctor** `selectNearbyBlocks(position.x, position.y, position.z, range, consumer)`
- **method** `void selectNearbyBlocks(double xPos, double yPos, double zPos, double range, @Nonnull TriIntConsumer consumer)`  
  _static_
- **method** `void selectNearbyEntities(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Ref<EntityStore> attacker, double range, @Nonnull Consumer<Ref<EntityStore>> consumer, @Nonnull Predicate<Ref<EntityStore>> filter)`  
  _static_
- **method** `void selectNearbyEntities(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Vector3d position, double range, @Nonnull Consumer<Ref<EntityStore>> consumer, @Nullable Predicate<Ref<EntityStore>> filter)`  
  _static_
- **method** `void selectTargetBlocks(@Nonnull CommandBuffer<EntityStore> paramCommandBuffer, @Nonnull Ref<EntityStore> paramRef, @Nonnull TriIntConsumer paramTriIntConsumer)`
- **method** `void selectTargetEntities(@Nonnull CommandBuffer<EntityStore> paramCommandBuffer, @Nonnull Ref<EntityStore> paramRef, BiConsumer<Ref<EntityStore>, Vector4d> paramBiConsumer, Predicate<Ref<EntityStore>> paramPredicate)`
- **method** `void tick(@Nonnull CommandBuffer<EntityStore> paramCommandBuffer, @Nonnull Ref<EntityStore> paramRef, float paramFloat1, float paramFloat2)`

