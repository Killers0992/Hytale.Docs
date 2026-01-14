# builtin/crafting/window/StructuralCraftingWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/window/StructuralCraftingWindow.java`

## Types

### class `StructuralCraftingWindow`

```java
public class StructuralCraftingWindow extends CraftingWindow /* */ implements ItemContainerWindow /* */ implements ItemContainerWindow /* */
```

#### Fields

- `boolean aHasHeaderCategory`
- `boolean bHasHeaderCategory`
- `< bound`
- `< bound`
- `int categoryA`
- `int categoryB`
- `int categoryCompare`
- `CombinedItemContainer combinedItemContainer`  
  _final_
- `CraftingManager craftingManager`
- `int currentIndex`
- `Item desiredItem`
- `int dividerIndex`
- `String dragSound`
- `int dragSoundIndex`
- `return false`
- `int i`
- `int i`
- `int i`
- `short index`
- `SimpleItemContainer inputContainer`  
  _final_
- `List<MaterialQuantity> inputMaterials`
- `ItemStack inputStack`
- `Inventory inventory`
- `EventRegistration inventoryRegistration`  
  _private_
- `ItemStack item`
- `List<ItemStack> itemStacks`
- `int j`
- `CraftingRecipe match`
- `ObjectList<CraftingRecipe> matchingRecipes`
- `ObjectList<CraftingRecipe> matchingRecipes`
- `int MAX_OPTIONS`  
  _final_
- `int newIndex`
- `String next`
- `return null`
- `return null`
- `return null`
- `ObjectArrayList objectArrayList`
- `SimpleItemContainer optionsContainer`  
  _final_
- `JsonArray optionSlotRecipes`
- `Int2ObjectMap<String> optionSlotToRecipeMap`  
  _final_
- `List<ItemStack> output`
- `Player player`
- `Player player`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `int priority`
- `return priority`
- `CraftingRecipe recipe`
- `CraftingRecipe recipe`
- `String recipeId`
- `List<CraftingRecipe> recipes`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `int selectedSlot`  
  _private_
- `BlockGroup set`
- `ItemSoundSet soundSet`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `StructuralCraftingBench structuralBench`
- `StructuralCraftingBench structuralBench`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `add(recipeId)`
- **ctor** `add(recipe)`
- **method** `void changeBlockType(@Nonnull Ref<EntityStore> ref, boolean down, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `compare(categoryA, categoryB)`
- **ctor** `dropAllItemStacks()`
- **ctor** `for(String category : requirement.categories)`
- **ctor** `for(String category : requirement.categories)`
- **ctor** `for(int i = 0; i < set.size()`
- **ctor** `for(int i = 0, bound = matchingRecipes.size()`
- **ctor** `for(int j = 0; j < this.optionsContainer.getCapacity()`
- **ctor** `for(int i = 0, bound = recipes.size()`
- **ctor** `get(ItemSoundEvent.Drop)`
- **ctor** `get(newIndex)`
- **ctor** `get(dividerIndex)`
- **ctor** `get(i)`
- **ctor** `get(j)`
- **ctor** `get(i)`
- **ctor** `getAsset(next)`
- **ctor** `getIndex(dragSound)`
- **ctor** `getInputMaterials(recipe)`
- **ctor** `getInventory()`
- **method** `ItemContainer getItemContainer()`  
  _public_
- **ctor** `getMatchingRecipes(itemStack)`
- **ctor** `getMatchingRecipes(inputStack)`
- **method** `ObjectList<CraftingRecipe> getMatchingRecipes(@Nullable ItemStack inputStack)`  
  _private_
- **ctor** `getOutputItemStacks(match)`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getSortingPriority(structuralBench, a)`
- **ctor** `getSortingPriority(structuralBench, b)`
- **method** `int getSortingPriority(StructuralCraftingBench bench, CraftingRecipe recipe)`  
  _static_
- **ctor** `getStore()`
- **ctor** `getStore()`
- **method** `void handleAction(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull WindowAction action)`  
  _public_
- **ctor** `hasHeaderCategory(structuralBench, a)`
- **ctor** `hasHeaderCategory(structuralBench, b)`
- **method** `boolean hasHeaderCategory(StructuralCraftingBench bench, CraftingRecipe recipe)`  
  _static_
- **ctor** `if(aHasHeaderCategory != bHasHeaderCategory)`
- **ctor** `if(item == null)`
- **ctor** `if(set == null)`
- **ctor** `if(currentIndex == -1)`
- **ctor** `if(down)`
- **ctor** `if(desiredItem == null)`
- **ctor** `if(this.inventoryRegistration != null)`
- **ctor** `if(recipeId != null)`
- **ctor** `if(inputStack == null)`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **method** `boolean isValidInput(FilterActionType filterActionType, ItemContainer itemContainer, short i, ItemStack itemStack)`  
  _private_
- **method** `new JsonArray()`
- **method** `new ObjectArrayList()`
- **method** `void onClose0()`  
  _public_
- **ctor** `onClose0()`
- **method** `boolean onOpen0()`  
  _public_
- **ctor** `onOpen0()`
- **method** `void playCraftSound(Ref<EntityStore> ref, Store<EntityStore> store, Item item)`  
  _private_
- **ctor** `playCraftSound(ref, store, desiredItem)`
- **ctor** `setGlobalFilter(FilterType.DENY_ALL)`
- **ctor** `size()`
- **ctor** `size()`
- **method** `void sortRecipes(ObjectList<CraftingRecipe> matching, StructuralCraftingBench structuralBench)`  
  _static_
- **ctor** `sortRecipes(matchingRecipes, structuralBench)`
- **method** `public StructuralCraftingWindow(BenchState benchState)`
- **ctor** `super(WindowType.StructuralCrafting, benchState)`
- **ctor** `unregister()`
- **method** `void updateRecipes()`  
  _private_

