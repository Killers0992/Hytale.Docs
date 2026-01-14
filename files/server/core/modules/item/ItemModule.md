# server/core/modules/item/ItemModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/item/ItemModule.java`

## Types

### class `ItemModule`

```java
public class ItemModule extends JavaPlugin
```

#### Fields

- `int amount`
- `ItemCategory[] children`
- `ItemCategory[] children`
- `String id`
- `ItemModule instance`  
  _static_
- `return instance`
- `ItemCategory[] itemCategories`
- `ItemDropList itemDropList`
- `PluginManifest MANIFEST`  
  _final_
- `ObjectArrayList objectArrayList`
- `ObjectArrayList<ItemStack> objectArrayList`
- `ObjectArrayList objectArrayList1`
- `ThreadLocalRandom random`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `add(id)`
- **ctor** `build()`
- **ctor** `current()`
- **ctor** `emptyList()`
- **ctor** `emptyList()`
- **ctor** `emptyList()`
- **method** `boolean exists(String key)`  
  _static_
- **method** `void flattenCategories(String parent, @Nonnull ItemCategory[] itemCategories, @Nonnull List<String> categoryIds)`  
  _private_
- **ctor** `flattenCategories(id + ".", children, categoryIds)`
- **ctor** `for(ItemCategory category : itemCategories)`
- **ctor** `for(ItemCategory category : itemCategories)`
- **ctor** `for(ItemDrop drop : objectArrayList1)`
- **method** `ItemModule get()`  
  _static_
- **ctor** `getAsset(dropListId)`
- **ctor** `getChildren()`
- **ctor** `getChildren()`
- **method** `List<String> getFlatItemCategoryList()`  
  _public_
- **method** `List<ItemStack> getRandomItemDrops(@Nullable String dropListId)`  
  _public_
- **ctor** `getRandomQuantity(random)`
- **ctor** `if(children != null)`
- **ctor** `if(amount > 0)`
- **method** `public ItemModule(@Nonnull JavaPluginInit init)`
- **ctor** `log("ItemModule::getRandomItemDrops - Tried to create ItemDrop for non-existent item in drop list id '%s'", dropListId)`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `requireNonNull(random)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **ctor** `toArray(x$0 -> new ItemCategory[x$0])`

