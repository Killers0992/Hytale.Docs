# builtin/crafting/CraftingPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/CraftingPlugin.java`

## Types

### class `CraftingPlugin`

```java
public class CraftingPlugin extends JavaPlugin
```

#### Fields

- `BenchRecipeRegistry benchRecipeRegistry`
- `BenchRecipeRegistry benchRecipeRegistry`
- `BenchRecipeRegistry benchRecipeRegistry`
- `BenchRequirement[] benchRequirement`
- `BlockStateRegistry blockStateRegistry`
- `CraftingManager> craftingManagerComponentType`
- `ComponentRegistryProxy<EntityStore> entityStoreRegistry`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `String[] generatedRecipes`
- `String id`
- `Iterable<String> incomingRecipes`
- `CraftingPlugin instance`  
  _static_
- `return instance`
- `Item item`
- `Item> itemAssetMap`
- `String[]> itemGeneratedRecipes`
- `Set<String> knownRecipes`
- `BenchUpgradeRequirement nextLevelUpgradeMaterials`
- `return null`
- `CraftingRecipe> object2ObjectOpenHashMap`
- `ObjectArrayList objectArrayList`
- `ObjectArrayList<CraftingRecipe> objectArrayList`
- `ObjectArrayList objectArrayList1`
- `ObjectArrayList<String> objectArrayList2`
- `ObjectOpenHashSet objectOpenHashSet`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerConfigData playerConfigData`
- `PlayerConfigData playerConfigData`
- `PlayerConfigData playerConfigData`
- `PlayerRef playerRefComponent`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `CraftingRecipe recipe`
- `BenchRecipeRegistry> registries`
- `BenchRecipeRegistry registry`
- `ItemResourceType[] resourceTypeId`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `add(id)`
- **ctor** `add(recipe)`
- **ctor** `addRecipe(benchRequirement, recipe)`
- **ctor** `computeBenchRecipeRegistries()`
- **ctor** `computeBenchRecipeRegistries()`
- **method** `void computeBenchRecipeRegistries()`  
  _static_
- **ctor** `computeIfAbsent(benchRequirement.id, BenchRecipeRegistry::new)`
- **method** `public CraftingPlugin(@Nonnull JavaPluginInit init)`
- **ctor** `for(ItemResourceType resTypeId : resourceTypeId)`
- **ctor** `for(CraftingRecipe generatedRecipe : objectArrayList1)`
- **ctor** `for(BenchRequirement requirement : benchRequirement)`
- **ctor** `for(String recipeId : incomingRecipes)`
- **method** `boolean forgetRecipe(@Nonnull Ref<EntityStore> ref, @Nonnull String itemId, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `get(benchId)`
- **ctor** `get(id)`
- **ctor** `get(benchId)`
- **method** `CraftingPlugin get()`  
  _static_
- **ctor** `getAsset(id)`
- **ctor** `getAsset(recipeId)`
- **ctor** `getAssetMap()`
- **method** `Set<String> getAvailableRecipesForCategory(String benchId, String benchCategoryId)`  
  _static_
- **method** `List<CraftingRecipe> getBenchRecipes(@Nonnull Bench bench)`  
  _static_
- **method** `List<CraftingRecipe> getBenchRecipes(BenchType benchType, String name)`  
  _static_
- **method** `List<CraftingRecipe> getBenchRecipes(BenchType benchType, String benchId, @Nullable String category)`  
  _static_
- **ctor** `getBenchRequirement()`
- **ctor** `getBlockStateRegistry()`
- **method** `CraftingManager> getCraftingManagerComponentType()`
- **ctor** `getEntityStoreRegistry()`
- **ctor** `getId()`
- **ctor** `getNextLevelUpgradeMaterials()`
- **ctor** `getPlayerConfigData()`
- **ctor** `getPlayerConfigData()`
- **ctor** `getPlayerConfigData()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRecipesForCategory(benchCategoryId)`
- **ctor** `getResourceTypes()`
- **method** `boolean hasCategory(@Nonnull CraftingRecipe recipe, String category)`  
  _static_
- **ctor** `if(benchRecipeRegistry == null)`
- **ctor** `if(benchRecipeRegistry == null)`
- **ctor** `if(generatedRecipes == null)`
- **ctor** `if(registry == null)`
- **ctor** `if(recipe == null)`
- **ctor** `isValidCraftingMaterial(itemStack)`
- **method** `boolean isValidCraftingMaterialForBench(BenchState benchState, ItemStack itemStack)`  
  _static_
- **method** `boolean isValidUpgradeMaterialForBench(BenchState benchState, ItemStack itemStack)`  
  _static_
- **method** `boolean learnRecipe(@Nonnull Ref<EntityStore> ref, @Nonnull String recipeId, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `of()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onItemAssetLoad(LoadedAssetsEvent<String, Item, DefaultAssetMap<String, Item>> event)`  
  _static_
- **method** `void onItemAssetRemove(@Nonnull RemovedAssetsEvent<String, Item, DefaultAssetMap<String, Item>> event)`  
  _static_
- **method** `void onRecipeLoad(LoadedAssetsEvent<String, CraftingRecipe, DefaultAssetMap<String, CraftingRecipe>> event)`  
  _static_
- **method** `void onRecipeRemove(RemovedAssetsEvent<String, CraftingRecipe, DefaultAssetMap<String, CraftingRecipe>> event)`  
  _static_
- **ctor** `put(WindowType.PocketCrafting, com.hypixel.hytale.builtin.crafting.window.FieldCraftingWindow::new)`
- **ctor** `recompute()`
- **ctor** `register("OpenProcessingBench", OpenProcessingBenchInteraction.class, OpenProcessingBenchInteraction.CODEC)`
- **ctor** `register(LoadedAssetsEvent.class, CraftingRecipe.class, CraftingPlugin::onRecipeLoad)`
- **ctor** `register(RemovedAssetsEvent.class, CraftingRecipe.class, CraftingPlugin::onRecipeRemove)`
- **ctor** `register(LoadedAssetsEvent.class, Item.class, CraftingPlugin::onItemAssetLoad)`
- **ctor** `register(RemovedAssetsEvent.class, Item.class, CraftingPlugin::onItemAssetRemove)`
- **ctor** `register("LearnRecipe", LearnRecipeInteraction.class, LearnRecipeInteraction.CODEC)`
- **ctor** `registerBlockState(ProcessingBenchState.class, "processingBench", ProcessingBenchState.CODEC)`
- **ctor** `registerComponent(CraftingManager.class, CraftingManager::new)`
- **ctor** `registerRootInteraction(BenchType.Crafting, OpenBenchPageInteraction.SIMPLE_CRAFTING_ROOT)`
- **ctor** `registerRootInteraction(BenchType.DiagramCrafting, OpenBenchPageInteraction.DIAGRAM_CRAFTING_ROOT)`
- **ctor** `registerRootInteraction(BenchType.StructuralCrafting, OpenBenchPageInteraction.STRUCTURAL_CRAFTING_ROOT)`
- **ctor** `removeRecipe(removedRecipeId)`
- **ctor** `sendKnownRecipes(ref, componentAccessor)`
- **ctor** `sendKnownRecipes(ref, componentAccessor)`
- **method** `void sendKnownRecipes(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `setKnownRecipes(knownRecipes)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`

### class `PlayerAddedSystem`

```java
static class PlayerAddedSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

