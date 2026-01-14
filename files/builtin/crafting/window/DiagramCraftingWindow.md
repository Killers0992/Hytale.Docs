# builtin/crafting/window/DiagramCraftingWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/window/DiagramCraftingWindow.java`

## Types

### class `DiagramCraftingWindow`

```java
public class DiagramCraftingWindow extends CraftingWindow /* */ implements ItemContainerWindow /* */ implements ItemContainerWindow /* */
```

#### Fields

- `boolean allSlotsFull`
- `boolean allSlotsFull`
- `return allSlotsFull`
- `DiagramCraftingBench bench`
- `CraftingBench.BenchCategory benchCategory`
- `CraftingBench.BenchItemCategory benchItemCategory`  
  _private_
- `return benchItemCategory`
- `List<CraftingRecipe> benchRecipes`
- `String category`  
  _private_
- `CombinedItemContainer combinedInputItemContainer`  
  _private_
- `CombinedItemContainer combinedItemContainer`  
  _private_
- `CombinedItemContainer combinedStorage`
- `DiagramCraftingBench craftingBench`
- `CraftingManager craftingManager`
- `return false`
- `short i`
- `short i`
- `short i`
- `short inputCapacity`
- `< inputCapacity`
- `SimpleItemContainer inputPrimaryContainer`  
  _private_
- `SimpleItemContainer inputSecondaryContainer`  
  _private_
- `Inventory inventory`
- `EventRegistration inventoryRegistration`  
  _private_
- `String itemCategory`  
  _private_
- `ItemStack itemStack`
- `ItemStack itemStack`
- `ItemStack itemStack`
- `List<ItemStack> itemStacks`
- `List<ItemStack> itemStacks`
- `List<ItemStack> itemStacks`
- `Set<String> knownRecipes`
- `continue label34`
- `HytaleLogger LOGGER`  
  _final_
- `boolean needsDropSlot`
- `return null`
- `return null`
- `ObjectArrayList objectArrayList`
- `ObjectArrayList objectArrayList`
- `ItemStack output`
- `SimpleItemContainer outputContainer`  
  _private_
- `Player player`
- `Player player`
- `Player player`
- `Player player`
- `Player playerComponent`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `ItemStack primaryItemStack`
- `ItemStack primaryItemStack`
- `CraftingRecipe recipe`
- `CraftingRecipe recipe`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `int requiredAmount`
- `boolean result`
- `return result`
- `JsonObject slot`
- `JsonObject slot`
- `JsonArray slots`
- `return slots`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`

#### Methods / Constructors

- **ctor** `add(recipe)`
- **method** `boolean collectRecipes(@Nonnull List<CraftingRecipe> recipes)`  
  _private_
- **method** `public DiagramCraftingWindow(@Nonnull ComponentAccessor<EntityStore> store, BenchState benchState)`
- **ctor** `dropAllItemStacks()`
- **ctor** `dropAllItemStacks()`
- **ctor** `dropAllItemStacks()`
- **method** `void finalize()`  
  _protected_
- **ctor** `for(i = 0; i < this.inputSecondaryContainer.getCapacity()`
- **ctor** `for(i = 0; i < this.combinedInputItemContainer.getCapacity()`
- **ctor** `forEnclosingClass()`
- **method** `JsonArray generateSlots(@Nonnull CombinedItemContainer combinedStorage, @Nonnull List<CraftingRecipe> recipes)`  
  _private_
- **ctor** `getBenchItemCategory(this.category, this.itemCategory)`
- **method** `CraftingBench.BenchItemCategory getBenchItemCategory(@Nullable String category, @Nullable String itemCategory)`  
  _private_
- **ctor** `getBenchRecipes()`
- **method** `List<CraftingRecipe> getBenchRecipes()`  
  _public_
- **ctor** `getCapacity()`
- **ctor** `getCombinedHotbarFirst()`
- **ctor** `getFirst()`
- **ctor** `getFirst()`
- **ctor** `getFirst()`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getInventory()`
- **method** `ItemContainer getItemContainer()`  
  _public_
- **ctor** `getItemStack(i)`
- **ctor** `getItemStack(i)`
- **ctor** `getItemStack(i)`
- **ctor** `getKnownRecipes()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getQuantity()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **method** `void handleAction(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull WindowAction action)`  
  _public_
- **ctor** `if(this.combinedInputItemContainer != null)`
- **method** `else if(needsDropSlot)`
- **method** `new IllegalArgumentException("Failed to get category!")`
- **method** `new IllegalStateException("Failed to unregister inventory event!")`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **method** `new JsonArray()`
- **method** `new JsonObject()`
- **method** `new JsonObject()`
- **ctor** `log("Multiple recipes defined for the same materials! %s", objectArrayList)`
- **method** `new ObjectArrayList()`
- **method** `void onClose0()`  
  _public_
- **ctor** `onClose0()`
- **method** `boolean onOpen0()`  
  _public_
- **ctor** `onOpen0()`
- **ctor** `registerChangeEvent(event -> { /* */ ObjectArrayList objectArrayList = new ObjectArrayList()`
- **ctor** `registerChangeEvent(EventPriority.LAST, this::updateInput)`
- **ctor** `setGlobalFilter(FilterType.ALLOW_OUTPUT_ONLY)`
- **ctor** `setGlobalFilter(FilterType.DENY_ALL)`
- **ctor** `setGlobalFilter(FilterType.ALLOW_ALL)`
- **ctor** `setGlobalFilter(FilterType.ALLOW_OUTPUT_ONLY)`
- **ctor** `setSlotFilter(FilterActionType.ADD, i, null)`
- **ctor** `setSlotFilter(FilterActionType.ADD, i, null)`
- **ctor** `setSlotFilter(FilterActionType.ADD, i, SlotFilter.DENY)`
- **ctor** `super(WindowType.DiagramCrafting, benchState)`
- **ctor** `unregister()`
- **method** `void updateInput(@Nonnull ItemContainer.ItemContainerChangeEvent event)`  
  _private_
- **method** `void updateInput(@Nullable ItemContainer container)`  
  _private_
- **ctor** `updateInventory(store, this.benchItemCategory)`
- **method** `void updateInventory(@Nonnull ComponentAccessor<EntityStore> store, @Nonnull CraftingBench.BenchItemCategory benchItemCategory)`  
  _private_

