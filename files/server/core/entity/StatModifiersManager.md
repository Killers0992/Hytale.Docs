# server/core/entity/StatModifiersManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/StatModifiersManager.java`

## Types

### class `StatModifiersManager`

```java
public class StatModifiersManager
```

#### Fields

- `double armorBrokenPenalty`
- `ItemContainer armorContainer`
- `ItemArmor armorItem`
- `ItemStack armorItemStack`
- `boolean broken`
- `BrokenPenalties brokenPenalties`
- `StaticModifier.CalculationType calculationType`
- `StaticModifier.CalculationType calculationType`
- `EntityEffect effect`
- `EffectControllerComponent effectControllerComponent`
- `Int2ObjectOpenHashMap<Object2FloatMap<StaticModifier.CalculationType>> effectModifiers`
- `Entity entity`
- `int entityStatType`
- `int entityStatType`
- `Int2ObjectMap.Entry<StaticModifier[]> entry`
- `Object2FloatMap.Entry<StaticModifier.CalculationType> entry`
- `Int2ObjectMap.Entry<StaticModifier[]> entry`
- `Int2ObjectMap.Entry<StaticModifier[]> entry`
- `Object2FloatMap.Entry<StaticModifier.CalculationType> entry`
- `Modifier existing`
- `StaticModifier existingStatic`
- `int i`
- `int i`
- `short i`
- `int i`
- `int i`
- `int index`
- `Inventory inventory`
- `ItemStack itemInHand`
- `Int2ObjectMap<StaticModifier[]> itemStatModifiers`
- `Int2ObjectMap<StaticModifier[]> itemStatModifiers`
- `IntIterator iterator`
- `String key`
- `String key`
- `LivingEntity livingEntity`
- `StaticModifier modifier`
- `StaticModifier modifier`
- `ObjectIterator<Int2ObjectMap.Entry<StaticModifier[]>> objectIterator`
- `ObjectIterator<Object2FloatMap.Entry<StaticModifier.CalculationType>> objectIterator`
- `ObjectIterator<Int2ObjectMap.Entry<StaticModifier[]>> objectIterator`
- `ObjectIterator<Int2ObjectMap.Entry<StaticModifier[]>> objectIterator`
- `ObjectIterator<Object2FloatMap.Entry<StaticModifier.CalculationType>> objectIterator`
- `int offset`
- `AtomicBoolean recalculate`  
  _final_
- `int statIndex`
- `Int2ObjectMap<Object2FloatMap<StaticModifier.CalculationType>> statModifiers`
- `Int2ObjectOpenHashMap<Object2FloatMap<StaticModifier.CalculationType>> statModifiers`
- `return statModifiers`
- `return statModifiers`
- `Int2ObjectOpenHashMap<Object2FloatMap<StaticModifier.CalculationType>> statModifiers`
- `Object2FloatMap<StaticModifier.CalculationType> statModifiersForEntityStat`
- `Object2FloatMap<StaticModifier.CalculationType> statModifiersForEntityStat`
- `Object2FloatMap<StaticModifier.CalculationType> statModifierToApply`
- `Object2FloatMap<StaticModifier.CalculationType> statModifierToApply`
- `IntSet statsToClear`  
  _final_
- `float value`
- `float value`
- `World world`

#### Methods / Constructors

- **ctor** `add(entityStatsToClear[i])`
- **ctor** `addArmorStatModifiers(armorItemStack, armorBrokenPenalty, statModifiers)`
- **method** `void addArmorStatModifiers(@Nonnull ItemStack itemStack, double brokenPenalties, @Nonnull Int2ObjectOpenHashMap<Object2FloatMap<StaticModifier.CalculationType>> statModifiers)`  
  _static_
- **method** `void addItemStatModifiers(@Nullable ItemStack itemStack, @Nonnull EntityStatMap entityStatMap, @Nonnull String prefix, @Nonnull Function<Item, Int2ObjectMap<StaticModifier[]>> toStatModifiers)`  
  _static_
- **method** `void applyEffectModifiers(@Nonnull EntityStatMap statMap, @Nonnull Int2ObjectMap<Object2FloatMap<StaticModifier.CalculationType>> statModifiers)`  
  _static_
- **ctor** `applyStatModifiers(statMap, statModifiers)`
- **method** `void applyStatModifiers(@Nonnull EntityStatMap statMap, @Nonnull Int2ObjectMap<Object2FloatMap<StaticModifier.CalculationType>> statModifiers)`  
  _static_
- **method** `new AtomicBoolean()`
- **ctor** `calculateEffectStatModifiers(ref, componentAccessor)`
- **method** `Int2ObjectOpenHashMap<Object2FloatMap<StaticModifier.CalculationType>> calculateEffectStatModifiers(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `clear()`
- **ctor** `clearAllStatModifiers(EntityStatMap.Predictable.SELF, entityStatMap, prefix, null)`
- **ctor** `clearAllStatModifiers(EntityStatMap.Predictable.SELF, entityStatMap, prefix, null)`
- **ctor** `clearAllStatModifiers(EntityStatMap.Predictable.SELF, entityStatMap, prefix, itemStatModifiers)`
- **method** `void clearAllStatModifiers(@Nonnull EntityStatMap.Predictable predictable, @Nonnull EntityStatMap entityStatMap, @Nonnull String prefix, @Nullable Int2ObjectMap<StaticModifier[]> excluding)`  
  _static_
- **ctor** `clearStatModifiers(EntityStatMap.Predictable.SELF, entityStatMap, statIndex, prefix, offset)`
- **ctor** `clearStatModifiers(predictable, entityStatMap, i, prefix, 0)`
- **method** `void clearStatModifiers(@Nonnull EntityStatMap.Predictable predictable, @Nonnull EntityStatMap entityStatMap, int statIndex, @Nonnull String prefix, int offset)`  
  _static_
- **ctor** `computeStatModifiers(brokenPenalties, inventory)`
- **method** `void computeStatModifiers(double brokenPenalty, @Nonnull Int2ObjectMap<Object2FloatMap<StaticModifier.CalculationType>> statModifiers, @Nonnull ItemStack itemInHand, @Nonnull Int2ObjectMap<StaticModifier[]> itemStatModifiers)`  
  _static_
- **method** `Int2ObjectMap<Object2FloatMap<StaticModifier.CalculationType>> computeStatModifiers(@Nonnull BrokenPenalties brokenPenalties, @Nonnull Inventory inventory)`  
  _static_
- **ctor** `for(int i = 0; i < entityStatsToClear.length; i++)`
- **ctor** `for(int i = 0; i < statMap.size()`
- **ctor** `for(i = 0; i < armorContainer.getCapacity()`
- **ctor** `for(int i = 0; i < entityStatMap.size()`
- **ctor** `for(int i = 0; i < statMap.size()`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `getAmount()`
- **ctor** `getAmount()`
- **ctor** `getArmor(0.0D)`
- **ctor** `getArmor()`
- **ctor** `getArmor()`
- **ctor** `getAsset(index)`
- **ctor** `getBrokenPenalties()`
- **ctor** `getEntity(ref, componentAccessor)`
- **ctor** `getEntityEffectIndex()`
- **ctor** `getIntKey()`
- **ctor** `getIntKey()`
- **ctor** `getIntKey()`
- **ctor** `getInventory()`
- **ctor** `getItemInHand()`
- **ctor** `getItemStack(i)`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **ctor** `getModifier(statIndex, key)`
- **ctor** `getStatModifiers()`
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(statModifiersForEntityStat == null)`
- **ctor** `if(armorItemStack != null)`
- **ctor** `if(itemStatModifiers == null)`
- **ctor** `if(existing instanceof StaticModifier)`
- **ctor** `if(statModifiersForEntityStat == null)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new IntOpenHashSet()`
- **ctor** `isBroken()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `void queueEntityStatsToClear(@Nonnull int[] entityStatsToClear)`  
  _public_
- **method** `void recalculateEntityStatModifiers(@Nonnull Ref<EntityStore> ref, @Nonnull EntityStatMap statMap, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `set(value)`
- **method** `void setRecalculate(boolean value)`  
  _public_

