# builtin/crafting/window/ProcessingBenchWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/window/ProcessingBenchWindow.java`

## Types

### class `ProcessingBenchWindow`

```java
public class ProcessingBenchWindow extends BenchWindow /* */ implements ItemContainerWindow /* */ implements ItemContainerWindow /* */
```

#### Fields

- `boolean active`  
  _private_
- `BenchState benchState`
- `int bitMask`
- `int bitMask`
- `JsonArray fuelArray`
- `JsonObject fuelObj`
- `float fuelTime`  
  _private_
- `ProcessingBench.ProcessingSlot[] input`
- `JsonArray inputArr`
- `float inputProgress`
- `Inventory inventory`
- `?> inventoryRegistration`
- `CombinedItemContainer itemContainer`  
  _private_
- `int maxFuel`  
  _private_
- `Player player`
- `PlayerRef playerRef`
- `ProcessingBench processingBench`
- `ProcessingBenchState processingBenchState`
- `Set<Short> processingFuelSlots`  
  _final_
- `Set<Short> processingSlots`  
  _final_
- `float progress`  
  _private_
- `float progress`
- `CraftingRecipe recipe`
- `Ref<EntityStore> ref`
- `JsonObject slotObj`
- `Store<EntityStore> store`
- `int tierLevel`
- `return true`

#### Methods / Constructors

- **ctor** `addAll(slots)`
- **ctor** `addAll(slots)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `for(Short processingSlot : slots)`
- **ctor** `for(Short processingFuelSlots : slots)`
- **ctor** `for(ProcessingBench.ProcessingSlot benchSlot : input)`
- **method** `JsonArray generateInventoryHints(@Nonnull Bench bench, @Nonnull CombinedItemContainer combinedInputItemContainer)`  
  _static_
- **ctor** `getBench()`
- **ctor** `getBenchTierLevel()`
- **method** `JsonObject getData()`  
  _public_
- **ctor** `getInput(tierLevel)`
- **ctor** `getInputProgress()`
- **ctor** `getInventory()`
- **ctor** `getItemContainer()`
- **method** `CombinedItemContainer getItemContainer()`  
  _public_
- **ctor** `getItemContainer()`
- **ctor** `getMaxFuel()`
- **ctor** `getPlayerRef()`
- **ctor** `getRecipe()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **method** `void handleAction(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull WindowAction action)`  
  _public_
- **ctor** `if(this.active != active)`
- **ctor** `if(this.fuelTime != fuelTime)`
- **ctor** `if(this.progress != progress)`
- **ctor** `if(input != null && input.length > 0)`
- **ctor** `if(benchSlot != null)`
- **ctor** `if(benchState instanceof ProcessingBenchState)`
- **ctor** `if(this.inventoryRegistration != null)`
- **method** `new IllegalArgumentException("Infinite fuelTime")`
- **method** `new IllegalArgumentException("Nan fuelTime")`
- **method** `new IllegalArgumentException("Infinite progress")`
- **method** `new IllegalArgumentException("Nan fuelTime")`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **ctor** `invalidate()`
- **ctor** `isActive()`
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
- **method** `public ProcessingBenchWindow(ProcessingBenchState benchState)`
- **method** `void setActive(boolean active)`  
  _public_
- **method** `void setFuelTime(float fuelTime)`  
  _public_
- **method** `void setMaxFuel(int maxFuel)`  
  _public_
- **method** `void setProcessingFuelSlots(Set<Short> slots)`  
  _public_
- **method** `void setProcessingSlots(Set<Short> slots)`  
  _public_
- **method** `void setProgress(float progress)`  
  _public_
- **ctor** `unregister()`
- **method** `void updateBenchTierLevel(int newValue)`  
  _public_
- **ctor** `updateBenchTierLevel(newValue)`
- **ctor** `updateInputSlots(tierLevel)`
- **method** `void updateInputSlots(int tierLevel)`  
  _private_
- **ctor** `updateInputSlots(newValue)`
- **ctor** `updateOutputSlots(tierLevel)`
- **method** `void updateOutputSlots(int tierLevel)`  
  _private_
- **ctor** `updateOutputSlots(newValue)`

