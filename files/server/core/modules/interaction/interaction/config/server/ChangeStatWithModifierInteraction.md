# server/core/modules/interaction/interaction/config/server/ChangeStatWithModifierInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/ChangeStatWithModifierInteraction.java`

## Types

### class `ChangeStatWithModifierInteraction`

```java
public class ChangeStatWithModifierInteraction extends ChangeStatBaseInteraction
```

#### Fields

- `ItemContainer armorContainer`
- `BuilderCodec<ChangeStatWithModifierInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `float cost`
- `Entity entity`
- `EntityStatMap entityStatMapComponent`
- `float flatModifier`
- `short i`
- `int index`
- `Int2FloatOpenHashMap int2FloatOpenHashMap`
- `ItemArmor.InteractionModifierId interactionModifierId`  
  _protected_
- `IntIterator<Integer> intIterator`
- `Inventory inventory`
- `Item item`
- `ItemStack itemStack`
- `LivingEntity livingEntity`
- `float multiplierModifier`
- `Ref<EntityStore> ref`
- `StaticModifier statModifier`
- `Int2ObjectMap<StaticModifier> statModifierMap`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `for(i = 0; i < armorContainer.getCapacity()`
- **ctor** `get(index)`
- **ctor** `get(index)`
- **ctor** `getAmount()`
- **ctor** `getAmount()`
- **ctor** `getArmor()`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getInventory()`
- **ctor** `getItem()`
- **ctor** `getItemStack(i)`
- **ctor** `hasNext()`
- **ctor** `if(entity instanceof LivingEntity)`
- **method** `new Int2FloatOpenHashMap(this.entityStats)`
- **ctor** `intValue()`
- **ctor** `iterator()`
- **ctor** `max(0.0F, 1.0F - multiplierModifier)`
- **ctor** `replace(index, cost)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

