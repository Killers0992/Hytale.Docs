# server/core/modules/interaction/interaction/config/server/EquipItemInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/EquipItemInteraction.java`

## Types

### class `EquipItemInteraction`

```java
public class EquipItemInteraction extends SimpleInstantInteraction
```

#### Fields

- `byte activeSlot`
- `ItemArmor armor`
- `ItemContainer armorContainer`
- `BuilderCodec<EquipItemInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `Entity entity`
- `Inventory inventory`
- `Item item`
- `ItemStack itemInHand`
- `LivingEntity livingEntity`
- `Ref<EntityStore> ref`
- `short slotId`
- `MoveTransaction<ItemStackTransaction> stackTransaction`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getArmor()`
- **ctor** `getArmor()`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getHeldItem()`
- **ctor** `getHeldItemSlot()`
- **ctor** `getInventory()`
- **ctor** `getItem()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `ordinal()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

