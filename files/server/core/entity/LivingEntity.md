# server/core/entity/LivingEntity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/LivingEntity.java`

## Types

### class `LivingEntity`

```java
abstract class LivingEntity extends Entity /* */
```

#### Fields

- `EventRegistration armorInventoryChangeEventRegistration`  
  _private_
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `BuilderCodec<LivingEntity> CODEC`  
  _final_
- `double currentFallDistance`  
  _protected_
- `int DEFAULT_ITEM_THROW_SPEED`  
  _final_
- `boolean fallDamageActive`
- `return false`
- `Inventory inventory`  
  _private_
- `return inventory`
- `return inventory`
- `boolean invulnerable`
- `boolean isEquipmentNetworkOutdated`  
  _private_
- `Item item`
- `Transform lookVec`
- `MovementStates movementStates`
- `MovementStatesComponent movementStatesComponent`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `ObjectArrayList objectArrayList`
- `Vector3d position`
- `Vector3d position`
- `ItemContainer section`
- `StatModifiersManager statModifiersManager`  
  _final_
- `boolean temp`
- `return temp`
- `ItemStackSlotTransaction transaction`
- `return transaction`
- `ListTransaction<ItemStackTransaction> transactionList`
- `TransformComponent transformComponent`
- `return true`
- `ItemStack updatedItemStack`
- `World world`

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean canApplyItemStackPenalties(Ref<EntityStore> ref, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean canBreathe(@Nonnull Ref<EntityStore> ref, @Nonnull BlockMaterial breathingMaterial, int fluidId, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean canDecreaseItemStackDurability(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean consumeEquipmentNetworkOutdated()`  
  _public_
- **method** `Inventory createDefaultInventory()`  
  _abstract_
- **method** `ItemStackSlotTransaction decreaseItemStackDurability(@Nonnull Ref<EntityStore> ref, @Nullable ItemStack itemStack, int inventoryId, int slotId, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `ensureCapacity(inventory, remainder)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **method** `double getCurrentFallDistance()`  
  _public_
- **method** `Inventory getInventory()`  
  _public_
- **ctor** `getItem()`
- **ctor** `getLook(ref, componentAccessor)`
- **ctor** `getMovementStates()`
- **method** `long getPackedMaterialAndFluidAtBreathingHeight(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getSectionById(inventoryId)`
- **method** `StatModifiersManager getStatModifiersManager()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `if(ensureCapacity)`
- **ctor** `if(fallDamageActive)`
- **ctor** `if(!movementStates.onGround)`
- **ctor** `indexChunkFromBlock(position.x, position.z)`
- **method** `void invalidateEquipmentNetwork()`  
  _public_
- **method** `public LivingEntity()`
- **method** `public LivingEntity(@Nonnull World world)`
- **method** `void moveTo(@Nonnull Ref<EntityStore> ref, double locX, double locY, double locZ, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `moveTo(ref, locX, locY, locZ, componentAccessor)`
- **method** `void setCurrentFallDistance(double currentFallDistance)`  
  _public_
- **ctor** `setEntity(this)`
- **ctor** `setInventory(inventory)`
- **method** `Inventory setInventory(Inventory inventory)`  
  _public_
- **method** `return setInventory(inventory, false)`
- **method** `Inventory setInventory(Inventory inventory, boolean ensureCapacity)`  
  _public_
- **method** `Inventory setInventory(Inventory inventory, boolean ensureCapacity, List<ItemStack> remainder)`  
  _public_
- **ctor** `setRecalculate(true)`
- **method** `new StatModifiersManager()`
- **ctor** `super(world)`
- **method** `String toString()`  
  _public_
- **ctor** `unregister()`
- **ctor** `unregister()`
- **method** `ItemStackSlotTransaction updateItemStackDurability(@Nonnull Ref<EntityStore> ref, @Nonnull ItemStack itemStack, ItemContainer container, int slotId, double durabilityChange, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `withIncreasedDurability(durabilityChange)`

