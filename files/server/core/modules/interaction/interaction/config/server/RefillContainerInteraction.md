# server/core/modules/interaction/interaction/config/server/RefillContainerInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/RefillContainerInteraction.java`

## Types

### class `RefillContainerInteraction`

```java
public class RefillContainerInteraction extends SimpleBlockInteraction
```

#### Fields

- `ItemStackSlotTransaction addFilledTransaction`
- `int[] allowedBlockIds`
- `int[] allowedFluidIds`  
  _protected_
- `String[] allowedFluids`  
  _protected_
- `BlockPosition blockPosition_`
- `BuilderCodec<RefillContainerInteraction> CODEC`  
  _final_
- `BuilderCodec<RefillState> CODEC`  
  _final_
- `ItemStack current`
- `double durability`  
  _protected_
- `Entity entity`
- `int fluidId`
- `FluidSection fluidSection`
- `Int2ObjectMap<String> fluidToState`  
  _protected_
- `LivingEntity livingEntity`
- `double newDurability`
- `ItemStack newItem`
- `Item newItemAsset`
- `String newState`
- `com.hypixel.hytale.protocol.RefillContainerInteraction p`
- `boolean placed`
- `Ref<EntityStore> ref`
- `ItemStack refilledContainer`
- `RefillState refillState`
- `RefillState> refillStateMap`
- `ItemStackSlotTransaction removeEmptyTransaction`
- `Ref<ChunkStore> section`
- `InteractionSyncData state`
- `ItemStackSlotTransaction transaction`
- `int transformedFluid`
- `String transformFluid`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `get(fluidId)`
- **ctor** `get(newState)`
- **method** `int[] getAllowedFluidIds()`  
  _protected_
- **ctor** `getAllowedFluidIds()`
- **ctor** `getAllowedFluidIds()`
- **method** `String[] getAllowedFluids()`  
  _public_
- **method** `double getDurability()`  
  _public_
- **ctor** `getEntity()`
- **ctor** `getFluidId(blockPosition_.x, blockPosition_.y, blockPosition_.z)`
- **method** `Int2ObjectMap<String> getFluidToState()`  
  _protected_
- **ctor** `getHeldItem()`
- **ctor** `getItemForState(newState)`
- **ctor** `getState()`
- **method** `String getTransformFluid()`  
  _public_
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(blockPosition_ == null)`
- **ctor** `if(newState == null)`
- **ctor** `if(newItemAsset == null)`
- **ctor** `if(refillState != null)`
- **ctor** `if(!placed)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `performBlockUpdate(blockPosition_.x, blockPosition_.y, blockPosition_.z)`
- **ctor** `RefillContainerInteraction()`
- **ctor** `setHeldItem(newItem)`
- **ctor** `setHeldItem(refilledContainer)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **ctor** `toArray()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **ctor** `withDurability(refillState.durability)`
- **ctor** `withIncreasedDurability(newDurability)`

### class `RefillState`

```java
static class RefillState
```

#### Fields

- `String[] allowedFluids`  
  _protected_
- `BuilderCodec<RefillState> CODEC`  
  _final_
- `double durability`  
  _protected_
- `String transformFluid`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `String[] getAllowedFluids()`  
  _public_
- **method** `double getDurability()`  
  _public_
- **method** `String getTransformFluid()`  
  _public_
- **method** `String toString()`  
  _public_

