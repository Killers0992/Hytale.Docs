# builtin/crafting/BenchRecipeRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/BenchRecipeRegistry.java`

## Types

### class `BenchRecipeRegistry`

```java
public class BenchRecipeRegistry
```

#### Fields

- `Set<String> allMaterialIds`  
  _final_
- `Set<String> allMaterialResourceType`  
  _final_
- `String benchId`  
  _final_
- `BenchRequirement[] benchRequirements`
- `Set<String>> categoryMap`
- `return false`
- `return false`
- `Set<String>> itemToIncomingRecipe`
- `boolean matchesRegistry`
- `ObjectArrayList<CraftingRecipe> objectArrayList`
- `ObjectOpenHashSet<String> objectOpenHashSet`
- `CraftingRecipe recipe`
- `CraftingRecipe recipe`
- `Set<String> recipes`
- `return recipes`
- `ItemResourceType[] resourceTypeId`
- `BenchRecipeRegistry that`
- `return true`
- `return true`
- `Set<String> uncategorizedRecipes`  
  _final_

#### Methods / Constructors

- **ctor** `add(recipe)`
- **ctor** `add(recipeId)`
- **ctor** `addAll(recipes)`
- **method** `void addRecipe(@Nonnull BenchRequirement benchRequirement, @Nonnull CraftingRecipe recipe)`  
  _public_
- **method** `public BenchRecipeRegistry(String benchId)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `emptySet()`
- **method** `boolean equals(Object o)`  
  _public_
- **ctor** `extractMaterialFromRecipes(recipes)`
- **ctor** `extractMaterialFromRecipes(this.uncategorizedRecipes)`
- **method** `void extractMaterialFromRecipes(Set<String> recipes)`  
  _private_
- **ctor** `for(String category : benchRequirement.categories)`
- **ctor** `for(String recipeId : objectOpenHashSet)`
- **ctor** `for(String recipeId : recipes)`
- **ctor** `for(BenchRequirement requirement : benchRequirements)`
- **ctor** `for(ItemResourceType resTypeId : resourceTypeId)`
- **ctor** `get(itemId)`
- **ctor** `get(benchCategoryId)`
- **method** `CraftingRecipe[] getAllRecipes()`  
  _public_
- **ctor** `getAsset(recipeId)`
- **ctor** `getAsset(recipeId)`
- **ctor** `getBenchRequirement()`
- **method** `Iterable<String> getIncomingRecipesForItem(@Nonnull String itemId)`  
  _public_
- **method** `Set<String> getRecipesForCategory(@Nonnull String benchCategoryId)`  
  _public_
- **ctor** `getResourceTypes()`
- **ctor** `hash(new Object[] { this.benchId, this.categoryMap, this.uncategorizedRecipes, this.allMaterialIds, this.allMaterialResourceType })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(recipes == null)`
- **ctor** `if(benchRequirement.categories == null || benchRequirement.categories.length == 0)`
- **ctor** `if(recipe != null)`
- **ctor** `if(resourceTypeId != null)`
- **method** `boolean isValidCraftingMaterial(@Nonnull ItemStack itemStack)`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectOpenHashSet()`
- **method** `new ObjectOpenHashSet()`
- **method** `new ObjectOpenHashSet()`
- **method** `new ObjectOpenHashSet(this.uncategorizedRecipes)`
- **method** `void recompute()`  
  _public_
- **ctor** `remove(id)`
- **ctor** `remove(id)`
- **method** `void removeRecipe(@Nonnull String id)`  
  _public_
- **ctor** `toArray(x$0 -> new CraftingRecipe[x$0])`
- **method** `String toString()`  
  _public_

