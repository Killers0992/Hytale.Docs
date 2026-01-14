# server/core/modules/entity/item/ItemMergeSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/item/ItemMergeSystem.java`

## Types

### class `ItemMergeSystem`

```java
public class ItemMergeSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `int combinedTotal`
- `float f`
- `return false`
- `Interactable> interactableComponentType`
- `Item itemAsset`
- `ItemComponent itemComponent`
- `ItemComponent> itemComponentComponentType`
- `EntityStore>> itemSpatialComponent`
- `ItemStack itemStack`
- `int maxStack`
- `float newLifetime`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `DynamicLight otherDynamicLightComponent`
- `ItemComponent otherItemComponent`
- `ColorLight otherItemDynamicLight`
- `ItemStack otherItemStack`
- `int otherQuantity`
- `Ref<EntityStore> otherReference`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `float RADIUS`  
  _final_
- `Ref<EntityStore> reference`
- `ObjectList<Ref<EntityStore>> results`
- `EntityStore> spatialResource`
- `TimeResource timeResource`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `computeDynamicLight()`
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = results.iterator()`
- **ctor** `getComponent(index, this.itemComponentComponentType)`
- **ctor** `getComponent(otherReference, this.itemComponentComponentType)`
- **ctor** `getItem()`
- **ctor** `getItemStack()`
- **ctor** `getItemStack()`
- **ctor** `getMaxStack()`
- **ctor** `getPosition()`
- **ctor** `getQuantity()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getResource(this.itemSpatialComponent)`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `hasNext()`
- **ctor** `if(otherItemStack == null)`
- **ctor** `if(otherQuantity >= maxStack)`
- **ctor** `if(combinedTotal <= maxStack)`
- **ctor** `if(otherItemDynamicLight != null)`
- **ctor** `if(otherDynamicLightComponent != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public ItemMergeSystem(@Nonnull ComponentType<EntityStore, ItemComponent> itemComponentComponentType, @Nonnull ComponentType<EntityStore, Interactable> interactableComponentType, @Nonnull ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> itemSpatialComponent)`
- **ctor** `next()`
- **ctor** `removeEntity(otherReference, RemoveReason.REMOVE)`
- **ctor** `setColorLight(otherItemDynamicLight)`
- **ctor** `setItemStack(null)`
- **ctor** `setItemStack(itemStack)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `withQuantity(combinedTotal)`
- **ctor** `withQuantity(maxStack)`

