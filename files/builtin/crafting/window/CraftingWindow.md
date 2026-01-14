# builtin/crafting/window/CraftingWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/window/CraftingWindow.java`

## Types

### class `CraftingWindow`

```java
abstract class CraftingWindow extends BenchWindow /* */
```

#### Fields

- `Bench bench`
- `BlockType blockType`
- `JsonArray categories`
- `JsonObject category`
- `String CRAFT_COMPLETED`  
  _final_
- `String CRAFT_COMPLETED_INSTANT`  
  _final_
- `CraftingBench craftingBench`
- `return false`
- `return false`
- `GameplayConfig gameplayConfig`
- `int i`
- `JsonArray itemCategories`
- `JsonObject itemCategory`
- `int[] memoriesAmountPerLevel`
- `MemoriesGameplayConfig memoriesConfig`
- `JsonArray memoriesPerLevel`
- `Player player`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `int quantity`
- `CraftingRecipe recipe`
- `String recipeId`
- `Set<String> recipes`
- `JsonArray recipesArray`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `int SET_BLOCK_SETTINGS`  
  _final_
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `return true`
- `return true`
- `World world`
- `WorldChunk worldChunk`

#### Methods / Constructors

- **ctor** `add(recipeId)`
- **method** `public CraftingWindow(@Nonnull WindowType windowType, BenchState benchState)`
- **method** `boolean craftSimpleItem(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull CraftingManager craftingManager, @Nonnull CraftRecipeAction action)`  
  _static_
- **ctor** `disconnect("Attempted to craft unknown recipe!")`
- **ctor** `for(String recipeId : recipes)`
- **ctor** `for(int i = 0; i < memoriesAmountPerLevel.length; i++)`
- **ctor** `get(gameplayConfig)`
- **ctor** `getAsset(recipeId)`
- **ctor** `getBlockType(this.x, this.y, this.z)`
- **ctor** `getGameplayConfig()`
- **ctor** `getMemoriesAmountPerLevel()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(bench instanceof CraftingBench)`
- **ctor** `if(recipes != null)`
- **ctor** `if(memoriesConfig != null)`
- **ctor** `if(memoriesAmountPerLevel != null && memoriesAmountPerLevel.length > 1)`
- **ctor** `if(recipe == null)`
- **method** `new JsonArray()`
- **method** `new JsonArray()`
- **method** `new JsonArray()`
- **method** `new JsonArray()`
- **method** `new JsonObject()`
- **method** `new JsonObject()`
- **method** `void onClose0()`  
  _public_
- **ctor** `onClose0()`
- **method** `boolean onOpen0()`  
  _protected_
- **ctor** `onOpen0()`
- **method** `void setBlockInteractionState(@Nonnull String state, @Nonnull World world, int setBlockSettings)`  
  _public_
- **ctor** `setBlockInteractionState(this.x, this.y, this.z, blockType, state, true)`
- **ctor** `super(windowType, benchState)`

