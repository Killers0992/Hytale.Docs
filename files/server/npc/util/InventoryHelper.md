# server/npc/util/InventoryHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/InventoryHelper.java`

## Types

### class `InventoryHelper`

```java
public class InventoryHelper
```

#### Fields

- `byte activeHotbarSlot`
- `ItemArmor armor`
- `CombinedItemContainer container`
- `CombinedItemContainer container`
- `int count`
- `return count`
- `int count`
- `return count`
- `short DEFAULT_NPC_HOTBAR_SLOTS`  
  _final_
- `short DEFAULT_NPC_INVENTORY_SLOTS`  
  _final_
- `short DEFAULT_NPC_TOOL_SLOTS`  
  _final_
- `short DEFAULT_NPC_UTILITY_SLOTS`  
  _final_
- `ItemDropList dropList`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `ItemContainer hotbar`
- `ItemContainer hotbar`
- `ItemContainer hotbar`
- `ItemContainer hotbar`
- `ItemContainer hotbar`
- `int i`
- `byte i`
- `return i`
- `short i`
- `return i`
- `byte i`
- `return i`
- `short i`
- `return i`
- `short i`
- `return i`
- `short i`
- `short i`
- `Item item`
- `ItemStack item`
- `ItemStack item`
- `Item item`
- `ItemStack itemStack`
- `short MAX_NPC_HOTBAR_SLOTS`  
  _final_
- `short MAX_NPC_INVENTORY_SLOTS`  
  _final_
- `short MAX_NPC_UTILITY_SLOTS`  
  _final_
- `return null`
- `String pattern`
- `byte slot`
- `byte slot`
- `short slot`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `ItemContainer utility`
- `ItemContainer utility`

#### Methods / Constructors

- **method** `boolean checkHotbarSlot(@Nonnull Inventory inventory, byte slot)`  
  _static_
- **method** `boolean checkOffHandSlot(@Nonnull Inventory inventory, byte slot)`  
  _static_
- **method** `boolean clearItemInHand(@Nonnull Inventory inventory, byte slotHint)`  
  _static_
- **method** `boolean containsItem(@Nonnull Inventory inventory, String name)`  
  _static_
- **method** `boolean containsItem(@Nonnull Inventory inventory, List<String> name)`  
  _static_
- **method** `int countFreeSlots(@Nonnull ItemContainer container)`  
  _static_
- **method** `int countItems(@Nonnull ItemContainer container, List<String> name)`  
  _static_
- **method** `ItemStack createItem(@Nullable String name)`  
  _static_
- **ctor** `createItem(armorItem)`
- **ctor** `exists(name)`
- **method** `byte findHotbarEmptySlot(@Nonnull Inventory inventory)`  
  _static_
- **ctor** `findHotbarEmptySlot(inventory)`
- **ctor** `findHotbarEmptySlot(inventory)`
- **method** `byte findHotbarSlotWithItem(@Nonnull Inventory inventory, String name)`  
  _static_
- **method** `short findHotbarSlotWithItem(@Nonnull Inventory inventory, List<String> name)`  
  _static_
- **ctor** `findHotbarSlotWithItem(inventory, name)`
- **method** `short findInventorySlotWithItem(@Nonnull Inventory inventory, String name)`  
  _static_
- **method** `short findInventorySlotWithItem(@Nonnull Inventory inventory, List<String> name)`  
  _static_
- **ctor** `for(int i = 0; i < patterns.size()`
- **ctor** `for(byte i = 0; i < hotbar.getCapacity()`
- **ctor** `for(short i = 0; i < hotbar.getCapacity()`
- **ctor** `for(byte i = 0; i < hotbar.getCapacity()`
- **ctor** `for(short i = 0; i < container.getCapacity()`
- **ctor** `for(short i = 0; i < container.getCapacity()`
- **ctor** `for(short i = 0; i < container.getCapacity()`
- **ctor** `for(short i = 0; i < container.getCapacity()`
- **ctor** `get(i)`
- **ctor** `getActiveHotbarSlot()`
- **ctor** `getArmor()`
- **ctor** `getAsset(name)`
- **ctor** `getAsset(name)`
- **ctor** `getCombinedHotbarFirst()`
- **ctor** `getCombinedHotbarFirst()`
- **ctor** `getHotbar()`
- **ctor** `getHotbar()`
- **ctor** `getHotbar()`
- **ctor** `getHotbar()`
- **ctor** `getHotbar()`
- **ctor** `getItem()`
- **ctor** `getItemStack(i)`
- **ctor** `getItemStack(i)`
- **ctor** `getQuantity()`
- **ctor** `getUtility()`
- **ctor** `getUtility()`
- **method** `boolean holdsItem(@Nonnull Inventory inventory, String name)`  
  _static_
- **method** `boolean hotbarContainsItem(@Nonnull Inventory inventory, String name)`  
  _static_
- **method** `boolean hotbarContainsItem(@Nonnull Inventory inventory, List<String> name)`  
  _static_
- **ctor** `if(slot >= 0)`
- **ctor** `if(slot >= 0)`
- **ctor** `if(slotHint == -1)`
- **ctor** `if(slotHint == -1)`
- **ctor** `if(itemStack == null)`
- **ctor** `if(item == null)`
- **ctor** `if(armor == null)`
- **method** `boolean itemDropListKeyExists(@Nullable String name)`  
  _static_
- **method** `boolean itemKeyExists(@Nullable String name)`  
  _static_
- **method** `boolean itemKeyIsBlockType(@Nullable String name)`  
  _static_
- **method** `new ItemStack(name, 1)`
- **method** `boolean matchesItem(@Nullable String pattern, @Nonnull ItemStack itemStack)`  
  _static_
- **method** `boolean matchesItem(@Nullable List<String> patterns, @Nonnull ItemStack itemStack)`  
  _static_
- **method** `boolean matchesPatterns(@Nonnull List<String> patterns, @Nullable String name)`  
  _static_
- **ctor** `ordinal()`
- **method** `void removeItemInHand(@Nonnull Inventory inventory)`  
  _static_
- **ctor** `return(dropList != null)`
- **ctor** `setActiveHotbarSlot(slot)`
- **ctor** `setActiveHotbarSlot(slot)`
- **ctor** `setActiveHotbarSlot(slot)`
- **ctor** `setActiveHotbarSlot(slot)`
- **ctor** `setActiveHotbarSlot(slotHint)`
- **ctor** `setActiveUtilitySlot(slot)`
- **method** `boolean setHotbarItem(@Nonnull Inventory inventory, @Nullable String name, byte slot)`  
  _static_
- **method** `void setHotbarSlot(@Nonnull Inventory inventory, byte slot)`  
  _static_
- **method** `boolean setOffHandItem(@Nonnull Inventory inventory, @Nullable String name, byte slot)`  
  _static_
- **method** `void setOffHandSlot(@Nonnull Inventory inventory, byte slot)`  
  _static_
- **ctor** `succeeded()`
- **method** `boolean useArmor(@Nonnull ItemContainer armorInventory, @Nullable String armorItem)`  
  _static_
- **method** `return useArmor(armorInventory, itemStack)`
- **method** `boolean useArmor(@Nonnull ItemContainer armorInventory, @Nullable ItemStack itemStack)`  
  _static_
- **method** `boolean useItem(@Nonnull Inventory inventory, @Nullable String name, byte slotHint)`  
  _static_
- **method** `boolean useItem(@Nonnull Inventory inventory, @Nullable String name)`  
  _static_

