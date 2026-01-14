# server/core/modules/interaction/interaction/config/server/ModifyInventoryInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/ModifyInventoryInteraction.java`

## Types

### class `ModifyInventoryInteraction`

```java
public class ModifyInventoryInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `double adjustHeldItemDurability`  
  _private_
- `int adjustHeldItemQuantity`  
  _private_
- `String brokenItem`  
  _private_
- `BuilderCodec<ModifyInventoryInteraction> CODEC`  
  _final_
- `CombinedItemContainer combinedHotbarFirst`
- `CommandBuffer<EntityStore> commandBuffer`
- `boolean hasRequiredGameMode`
- `ItemStack heldItem`
- `boolean isTransformation`
- `ItemStack item`
- `Message itemNameMessage`
- `ItemStackSlotTransaction itemStackSlotTransaction`
- `ItemStack itemToAdd`  
  _private_
- `ItemStack itemToRemove`  
  _private_
- `boolean justBroke`
- `String messageKey`
- `ItemStack newItem`
- `Boolean notifyOnBreak`  
  _private_
- `String notifyOnBreakMessage`  
  _private_
- `com.hypixel.hytale.protocol.ModifyInventoryInteraction p`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `ItemStackTransaction removeItemStack`
- `GameMode requiredGameMode`  
  _private_
- `boolean shouldNotify`
- `ItemStackSlotTransaction slotTransaction`
- `int soundEventIndex`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getCombinedHotbarFirst()`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getHeldItem()`
- **ctor** `getHeldItem()`
- **ctor** `getSoundEventIndex("SFX_Item_Break")`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(this.itemToRemove != null)`
- **ctor** `if(heldItem != null && this.adjustHeldItemQuantity != 0)`
- **ctor** `if(this.adjustHeldItemQuantity < 0)`
- **ctor** `if(this.brokenItem != null)`
- **ctor** `if(justBroke && shouldNotify)`
- **ctor** `if(playerRefComponent != null)`
- **method** `new ItemStack(this.brokenItem, 1)`
- **ctor** `ModifyInventoryInteraction()`
- **ctor** `playSoundEvent2dToPlayer(playerRefComponent, soundEventIndex, SoundCategory.SFX)`
- **ctor** `removeItemStack(this.itemToRemove, true, true)`
- **ctor** `setHeldItem(newItem)`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `withIncreasedDurability(this.adjustHeldItemDurability)`

