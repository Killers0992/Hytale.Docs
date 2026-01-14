# server/core/asset/type/blocktype/config/bench/StructuralCraftingBench.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/bench/StructuralCraftingBench.java`

## Types

### class `StructuralCraftingBench`

```java
public class StructuralCraftingBench extends Bench /* */
```

#### Fields

- `boolean allowBlockGroupCycling`  
  _private_
- `boolean alwaysShowInventoryHints`  
  _private_
- `Object2IntMap<String> categoryToIndexMap`  
  _private_
- `BuilderCodec<StructuralCraftingBench> CODEC`  
  _final_
- `String[] headerCategories`  
  _private_
- `ObjectOpenHashSet<String> headerCategoryMap`  
  _private_
- `int i`
- `String[] sortedCategories`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(int i = 0; i < this.sortedCategories.length; i++)`
- **method** `int getCategoryIndex(@Nonnull String category)`  
  _public_
- **ctor** `getOrDefault(category, 2147483647)`
- **ctor** `if(this.headerCategories != null)`
- **ctor** `if(this.sortedCategories == null)`
- **method** `boolean isHeaderCategory(@Nonnull String category)`  
  _public_
- **method** `new Object2IntOpenHashMap()`
- **method** `new ObjectOpenHashSet()`
- **method** `void processConfig()`  
  _private_
- **ctor** `put(this.sortedCategories[i], i)`
- **method** `boolean shouldAllowBlockGroupCycling()`  
  _public_
- **method** `boolean shouldAlwaysShowInventoryHints()`  
  _public_
- **method** `String toString()`  
  _public_

