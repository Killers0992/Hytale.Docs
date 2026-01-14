# server/core/modules/entity/item/ItemComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/item/ItemComponent.java`

## Types

### class `ItemComponent`

```java
public class ItemComponent implements Component<EntityStore>
```

#### Fields

- `BlockType blockType`
- `Vector3d circlePos`
- `BuilderCodec<ItemComponent> CODEC`  
  _final_
- `ItemEntityConfig config`
- `float DEFAULT_MERGE_DELAY`  
  _final_
- `float DEFAULT_PICKUP_DELAY`  
  _final_
- `ItemEntityConfig defaultConfig`
- `ItemEntityConfig defaultConfig`
- `float DROPPED_ITEM_HORIZONTAL_BOUNCE_VELOCITY`  
  _final_
- `float DROPPED_ITEM_VERTICAL_BOUNCE_VELOCITY`  
  _final_
- `ColorLight dynamicLight`
- `return dynamicLight`
- `return false`
- `return false`
- `Holder<EntityStore> holder`
- `return holder`
- `Holder<EntityStore> holder`
- `return holder`
- `Holder<EntityStore> holder`
- `return holder`
- `boolean isNetworkOutdated`  
  _private_
- `Item item`
- `ItemComponent itemComponent`
- `ItemComponent itemComponent`
- `ItemEntityConfig itemEntityConfig`
- `Holder<EntityStore> itemEntityHolder`
- `HeadRotation itemHeadRotationComponent`
- `ItemComponent itemItemComponent`
- `ItemStack itemStack`  
  _private_
- `ItemStack itemStack`
- `return itemStack`
- `TransformComponent itemTransformComponent`
- `CircleIterator iterator`
- `HytaleLogger LOGGER`  
  _final_
- `float mergeDelay`  
  _private_
- `String newItemId`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `float PICKUP_DELAY_DROPPED`  
  _final_
- `float PICKUP_THROTTLE`  
  _final_
- `float pickupDelay`  
  _private_
- `PickupItemComponent pickupItemComponent`
- `PickupItemComponent pickupItemComponent`
- `float pickupRange`  
  _private_
- `float pickupThrottle`  
  _private_
- `int quantity`
- `float randomAngleOffset`
- `ItemStack remainder`
- `boolean removedByPlayerPickup`  
  _private_
- `boolean temp`
- `return temp`
- `float tempTtl`
- `TimeResource timeResource`
- `ItemStackTransaction transaction`
- `return true`
- `return true`
- `return true`
- `Float ttl`
- `World world`

#### Methods / Constructors

- **ctor** `addItemStack(itemStack)`
- **method** `ItemStack addToItemContainer(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> itemRef, @Nonnull ItemContainer itemContainer)`  
  _static_
- **ctor** `build()`
- **method** `boolean canPickUp()`  
  _public_
- **method** `ItemComponent clone()`  
  _public_
- **method** `ColorLight computeDynamicLight()`  
  _public_
- **method** `float computeLifetimeSeconds(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `computeLifetimeSeconds(accessor)`
- **method** `boolean consumeNetworkOutdated()`  
  _public_
- **ctor** `emptyArray()`
- **ctor** `forEnclosingClass()`
- **method** `Holder<EntityStore> generateItemDrop(@Nonnull ComponentAccessor<EntityStore> accessor, @Nullable ItemStack itemStack, @Nonnull Vector3d position, @Nonnull Vector3f rotation, float velocityX, float velocityY, float velocityZ)`  
  _static_
- **method** `Holder<EntityStore>[] generateItemDrops(@Nonnull ComponentAccessor<EntityStore> accessor, @Nonnull List<ItemStack> itemStacks, @Nonnull Vector3d position, @Nonnull Vector3f rotation)`  
  _static_
- **method** `Holder<EntityStore> generatePickedUpItem(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> targetRef, @Nonnull Vector3d targetPosition)`  
  _static_
- **method** `Holder<EntityStore> generatePickedUpItem(@Nonnull ItemStack itemStack, @Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> targetRef)`  
  _static_
- **method** `ItemComponent> getComponentType()`
- **ctor** `getItemComponentType()`
- **ctor** `getItemEntityConfig()`
- **ctor** `getItemEntityConfig()`
- **method** `ItemStack getItemStack()`  
  _public_
- **ctor** `getItemStack()`
- **ctor** `getLight()`
- **ctor** `getLight()`
- **method** `float getPickupRadius(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getPickupRadius()`
- **ctor** `getQuantity()`
- **ctor** `getRemainder()`
- **ctor** `getTtl()`
- **ctor** `getWorld()`
- **ctor** `if(extraInfo instanceof BlockMigrationExtraInfo)`
- **ctor** `if(this.pickupRange < 0.0F)`
- **ctor** `if(item != null)`
- **ctor** `if(this.pickupThrottle <= 0.0F)`
- **ctor** `if(this.mergeDelay <= 0.0F)`
- **method** `boolean isRemovedByPlayerPickup()`  
  _public_
- **method** `public ItemComponent(@Nullable ItemStack itemStack)`
- **method** `public ItemComponent(@Nullable ItemStack itemStack, float mergeDelay, float pickupDelay, float pickupThrottle, boolean removedByPlayerPickup)`
- **method** `new ItemComponent(this.itemStack, this.mergeDelay, this.pickupDelay, this.pickupThrottle, this.removedByPlayerPickup)`
- **method** `new ItemComponent(itemStack)`
- **method** `public ItemComponent()`
- **ctor** `log("Attempted to drop invalid item %s at %s", itemStack, position)`
- **ctor** `map(item -> { /* */ Vector3d circlePos = iterator.next()`
- **ctor** `newHolder()`
- **ctor** `newHolder()`
- **ctor** `newHolder()`
- **method** `boolean pollMergeDelay(float dt)`  
  _public_
- **method** `boolean pollPickupDelay(float dt)`  
  _public_
- **method** `boolean pollPickupThrottle(float dt)`  
  _public_
- **ctor** `removeEntity(itemRef, RemoveReason.REMOVE)`
- **ctor** `return(this.pickupDelay <= 0.0F)`
- **ctor** `return(this.pickupDelay <= 0.0F)`
- **ctor** `set(velocityX, velocityY, velocityZ)`
- **method** `void setItemStack(@Nullable ItemStack itemStack)`  
  _public_
- **ctor** `setItemStack(remainder)`
- **method** `void setPickupDelay(float pickupDelay)`  
  _public_
- **ctor** `setPickupDelay(0.25F)`
- **method** `void setRemovedByPlayerPickup(boolean removedByPlayerPickup)`  
  _public_
- **ctor** `toArray(x$0 -> new Holder[x$0])`
- **ctor** `withQuantity(quantity)`

