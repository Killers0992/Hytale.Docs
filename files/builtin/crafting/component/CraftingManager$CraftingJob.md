# builtin/crafting/component/CraftingManager$CraftingJob.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/component/CraftingManager$CraftingJob.java`

## Types

### class `CraftingJob`

```java
class CraftingJob
```

#### Fields

- `ItemContainer inputItemContainer`  
  _final_
- `CraftingManager.InputRemovalType inputRemovalType`  
  _final_
- `int quantity`  
  _final_
- `int quantityCompleted`  
  _private_
- `int quantityStarted`  
  _private_
- `CraftingRecipe recipe`  
  _final_
- `Int2ObjectMap<List<ItemStack>> removedItems`  
  _final_
- `float timeSeconds`  
  _final_
- `float timeSecondsCompleted`  
  _private_
- `int transactionId`  
  _final_
- `CraftingWindow window`  
  _final_

#### Methods / Constructors

- **method** `public CraftingJob(@Nonnull CraftingWindow window, int transactionId, @Nonnull CraftingRecipe recipe, int quantity, float timeSeconds, @Nonnull ItemContainer inputItemContainer, @Nonnull CraftingManager.InputRemovalType inputRemovalType)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `String toString()`  
  _public_

