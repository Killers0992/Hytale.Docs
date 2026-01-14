# server/npc/corecomponents/entity/filters/EntityFilterInventory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterInventory.java`

## Types

### class `EntityFilterInventory`

```java
public class EntityFilterInventory extends EntityFilterBase /* */
```

#### Fields

- `boolean checkFreeSlots`  
  _final_
- `CombinedItemContainer container`
- `int COST`  
  _final_
- `int count`
- `int[] countRange`
- `LivingEntity entity`
- `return false`
- `int freeSlots`
- `int[] freeSlotsRange`
- `Inventory inventory`
- `String[] itemArray`
- `List<String> items`  
  _final_
- `int maxCount`  
  _final_
- `int maxFreeSlots`  
  _final_
- `int minCount`  
  _final_
- `int minFreeSlots`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `int cost()`  
  _public_
- **method** `public EntityFilterInventory(@Nonnull BuilderEntityFilterInventory builder, @Nonnull BuilderSupport support)`
- **ctor** `getCombinedHotbarUtilityConsumableStorage()`
- **ctor** `getCount(support)`
- **ctor** `getFreeSlotsRange(support)`
- **ctor** `getInventory()`
- **ctor** `getItems(support)`
- **ctor** `if(this.checkFreeSlots)`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `return(freeSlots >= this.minFreeSlots && freeSlots <= this.maxFreeSlots)`

