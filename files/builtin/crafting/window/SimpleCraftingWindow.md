# builtin/crafting/window/SimpleCraftingWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/window/SimpleCraftingWindow.java`

## Types

### class `SimpleCraftingWindow`

```java
public class SimpleCraftingWindow extends CraftingWindow /* */ implements MaterialContainerWindow /* */ implements MaterialContainerWindow /* */
```

#### Fields

- `boolean accepted`
- `CombinedItemContainer combined`
- `String completedState`
- `CraftRecipeAction craftAction`
- `CraftingManager craftingManager`
- `CraftingRecipe craftRecipe`
- `Player player`
- `CombinedItemContainer playerAndContainerInventory`
- `PlayerRef playerRef`
- `Vector3d pos`
- `Vector3d pos`
- `int quantity`
- `String recipeId`
- `World world`

#### Methods / Constructors

- **ctor** `add(this.x, this.y, this.z)`
- **ctor** `add(this.x, this.y, this.z)`
- **ctor** `disconnect("Attempted to craft unknown recipe!")`
- **ctor** `getAsset(recipeId)`
- **ctor** `getBlockCenter(this.rotationIndex, pos)`
- **ctor** `getBlockCenter(this.rotationIndex, pos)`
- **ctor** `getCombinedBackpackStorageHotbar()`
- **ctor** `getWorld()`
- **method** `void handleAction(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull WindowAction action)`  
  _public_
- **ctor** `if(action instanceof CraftRecipeAction)`
- **ctor** `if(craftRecipe == null)`
- **ctor** `if(accepted)`
- **method** `void init(@Nonnull PlayerRef playerRef, @Nonnull WindowManager manager)`  
  _public_
- **ctor** `init(playerRef, manager)`
- **ctor** `invalidateExtraResources()`
- **ctor** `setBlockInteractionState(completedState, world, 70)`
- **ctor** `setBlockInteractionState("BenchUpgrading", world, 70)`
- **method** `public SimpleCraftingWindow(BenchState benchState)`
- **ctor** `super(WindowType.BasicCrafting, benchState)`
- **method** `new Vector3d()`
- **method** `new Vector3d()`

