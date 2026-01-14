# builtin/crafting/window/FieldCraftingWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/window/FieldCraftingWindow.java`

## Types

### class `FieldCraftingWindow`

```java
public class FieldCraftingWindow extends Window /* */
```

#### Fields

- `JsonArray categories`
- `JsonObject category`
- `CraftRecipeAction craftAction`
- `CraftingManager craftingManager`
- `JsonArray itemsArray`
- `PlayerRef playerRef`
- `Set<String> recipes`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `return true`
- `JsonObject windowData`  
  _final_
- `World world`

#### Methods / Constructors

- **ctor** `add(recipeId)`
- **ctor** `addProperty("id", "Fieldcraft")`
- **ctor** `addProperty("name", "server.ui.inventory.fieldcraft.title")`
- **method** `public FieldCraftingWindow()`
- **ctor** `for(String recipeId : recipes)`
- **method** `JsonObject getData()`  
  _public_
- **ctor** `getPlayerRef()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **method** `void handleAction(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull WindowAction action)`  
  _public_
- **ctor** `if(recipes != null)`
- **ctor** `if(action instanceof CraftRecipeAction)`
- **ctor** `invalidate()`
- **method** `new JsonArray()`
- **method** `new JsonArray()`
- **method** `new JsonObject()`
- **method** `new JsonObject()`
- **method** `void onClose0()`  
  _public_
- **method** `boolean onOpen0()`  
  _public_
- **ctor** `super(WindowType.PocketCrafting)`

