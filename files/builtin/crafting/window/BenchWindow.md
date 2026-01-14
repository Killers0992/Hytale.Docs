# builtin/crafting/window/BenchWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/window/BenchWindow.java`

## Types

### class `BenchWindow`

```java
abstract class BenchWindow extends BlockWindow /* */ implements MaterialContainerWindow /* */ implements MaterialContainerWindow /* */
```

#### Fields

- `Bench bench`  
  _final_
- `String BENCH_UPGRADING`  
  _final_
- `BenchState benchState`  
  _final_
- `long CRAFTING_UPDATE_INTERVAL_MS`  
  _final_
- `float CRAFTING_UPDATE_MIN_PERCENT`  
  _final_
- `CraftingManager craftingManager`
- `CraftingManager craftingManagerComponent`
- `MaterialExtraResourcesSection extraResourcesSection`  
  _private_
- `Item item`
- `float lastUpdatePercent`  
  _private_
- `long lastUpdateTimeMs`  
  _private_
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `long time`
- `return true`
- `JsonObject windowData`  
  _final_
- `World world`

#### Methods / Constructors

- **method** `public BenchWindow(@Nonnull WindowType windowType, @Nonnull BenchState benchState)`
- **ctor** `checkProgressInvalidate(percent)`
- **ctor** `checkProgressInvalidate(percent)`
- **method** `void checkProgressInvalidate(float percent)`  
  _private_
- **ctor** `currentTimeMillis()`
- **ctor** `feedExtraResourcesSection(this.benchState, this.extraResourcesSection)`
- **ctor** `getBench()`
- **method** `int getBenchTierLevel()`  
  _protected_
- **method** `JsonObject getData()`  
  _public_
- **method** `MaterialExtraResourcesSection getExtraResourcesSection()`  
  _public_
- **ctor** `getItem()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(this.lastUpdatePercent != percent)`
- **ctor** `if(percent >= 1.0F || percent < this.lastUpdatePercent || percent - this.lastUpdatePercent > 0.05F || time - this.lastUpdateTimeMs > 500L || this.lastUpdateTimeMs == 0L)`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **method** `void invalidateExtraResources()`  
  _public_
- **method** `boolean isValid()`  
  _public_
- **ctor** `isValid()`
- **method** `new JsonObject()`
- **method** `new MaterialExtraResourcesSection()`
- **method** `void onClose0()`  
  _public_
- **method** `boolean onOpen0()`  
  _protected_
- **ctor** `setBench(this.x, this.y, this.z, this.blockType)`
- **ctor** `setNeedRebuild()`
- **ctor** `setValid(false)`
- **method** `void updateBenchTierLevel(int newValue)`  
  _public_
- **method** `void updateBenchUpgradeJob(float percent)`  
  _public_
- **ctor** `updateBenchUpgradeJob(0.0F)`
- **method** `void updateCraftingJob(float percent)`  
  _public_

