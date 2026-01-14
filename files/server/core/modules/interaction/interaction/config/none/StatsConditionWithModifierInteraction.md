# server/core/modules/interaction/interaction/config/none/StatsConditionWithModifierInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/StatsConditionWithModifierInteraction.java`

## Types

### class `StatsConditionWithModifierInteraction`

```java
public class StatsConditionWithModifierInteraction extends StatsConditionBaseInteraction /* */
```

#### Fields

- `ItemContainer armorContainer`
- `BuilderCodec<StatsConditionWithModifierInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `Int2FloatMap.Entry cost`
- `Entity entity`
- `EntityStatMap entityStatMapComponent`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `float flatModifier`
- `short i`
- `ItemArmor.InteractionModifierId interactionModifierId`  
  _protected_
- `Inventory inventory`
- `Item item`
- `ItemStack itemStack`
- `LivingEntity livingEntity`
- `float modifiedCost`
- `float modifiedCost`
- `return modifiedCost`
- `float multiplierModifier`
- `ObjectIterator<Int2FloatMap.Entry> objectIterator`
- `Ref<EntityStore> ref`
- `EntityStatValue stat`
- `StaticModifier statModifier`
- `Int2ObjectMap<StaticModifier> statModifierMap`
- `float statValue`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `float calculateDiscount(@Nullable Inventory inventory, int statIndex, float baseCost)`  
  _private_
- **method** `boolean canAfford(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `for(i = 0; i < armorContainer.getCapacity()`
- **ctor** `get(statIndex)`
- **ctor** `getAmount()`
- **ctor** `getAmount()`
- **ctor** `getArmor()`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getEntity(ref, componentAccessor)`
- **ctor** `getInventory()`
- **ctor** `getItem()`
- **ctor** `getItemStack(i)`
- **ctor** `hasNext()`
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(this.lessThan)`
- **ctor** `if(armorContainer != null)`
- **ctor** `iterator()`
- **ctor** `max(0.0F, 1.0F - multiplierModifier)`
- **ctor** `next()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

