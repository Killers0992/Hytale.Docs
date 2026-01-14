# server/core/asset/type/blocktype/config/bench/ProcessingBench.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/bench/ProcessingBench.java`

## Types

### class `ProcessingBench`

```java
public class ProcessingBench extends Bench /* */
```

#### Fields

- `boolean allowNoInputProcessing`  
  _protected_
- `BuilderCodec<ProcessingBench> CODEC`  
  _final_
- `BuilderCodec<ProcessingSlot> CODEC`  
  _final_
- `BuilderCodec<ExtraOutput> CODEC`  
  _final_
- `String endSoundEventId`  
  _protected_
- `int endSoundEventIndex`  
  _transient_
- `ExtraOutput extraOutput`  
  _protected_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `boolean filterValidIngredients`  
  _protected_
- `ProcessingSlot[] fuel`  
  _protected_
- `String fuelDropItemId`  
  _protected_
- `String icon`  
  _protected_
- `String iconId`  
  _protected_
- `String iconItem`  
  _protected_
- `String iconName`  
  _protected_
- `MaterialQuantity[] ignoredFuelSources`  
  _private_
- `ProcessingSlot[] input`  
  _protected_
- `int maxFuel`  
  _protected_
- `String name`
- `String name`
- `MaterialQuantity[] outputs`  
  _private_
- `int outputSlotsCount`  
  _protected_
- `int perFuelItemsConsumed`  
  _private_
- `String resourceTypeId`  
  _protected_
- `ProcessingSlot[] result`
- `return result`
- `int result`
- `return result`
- `int result`
- `return result`
- `ProcessingBench that`
- `ExtraOutput that`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `afterDecode(p -> { if (p.icon != null)`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **method** `boolean equals(Object o)`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `public ExtraOutput()`
- **ctor** `for(MaterialQuantity mat : this.ignoredFuelSources)`
- **method** `String getEndSoundEventId()`  
  _public_
- **method** `int getEndSoundEventIndex()`  
  _public_
- **method** `ExtraOutput getExtraOutput()`  
  _public_
- **method** `ProcessingSlot[] getFuel()`  
  _public_
- **method** `String getFuelDropItemId()`  
  _public_
- **method** `String getIcon()`  
  _public_
- **method** `String getIconId()`  
  _public_
- **method** `String getIconItem()`  
  _public_
- **method** `String getIconName()`  
  _public_
- **ctor** `getIndex(p.endSoundEventId)`
- **method** `ProcessingSlot[] getInput(int tierLevel)`  
  _public_
- **method** `int getMaxFuel()`  
  _public_
- **method** `MaterialQuantity[] getOutputs()`  
  _public_
- **method** `int getOutputSlotsCount(int tierLevel)`  
  _public_
- **method** `int getPerFuelItemsConsumed()`  
  _public_
- **method** `String getResourceTypeId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `hashCode(this.allowNoInputProcessing)`
- **ctor** `hashCode(this.extraOutput)`
- **ctor** `hashCode(this.fuelDropItemId)`
- **ctor** `hashCode(this.iconItem)`
- **ctor** `hashCode(this.icon)`
- **ctor** `hashCode(this.iconName)`
- **ctor** `hashCode(this.iconId)`
- **ctor** `hashCode(this.endSoundEventId)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(p.iconId == null)`
- **ctor** `if(p.iconName == null)`
- **method** `boolean isIgnoredFuelSource(Item id)`  
  _public_
- **method** `boolean shouldAllowNoInputProcessing()`  
  _public_
- **method** `boolean shouldFilterValidIngredients()`  
  _public_
- **ctor** `toLowerCase(Locale.ROOT)`
- **ctor** `toLowerCase(Locale.ROOT)`

### class `ProcessingSlot`

```java
static class ProcessingSlot extends Bench.BenchSlot /* */
```

#### Fields

- `BuilderCodec<ProcessingSlot> CODEC`  
  _final_
- `boolean filterValidIngredients`  
  _protected_
- `String resourceTypeId`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `String getResourceTypeId()`  
  _public_
- **method** `boolean shouldFilterValidIngredients()`  
  _public_

### class `ExtraOutput`

```java
static class ExtraOutput
```

#### Fields

- `BuilderCodec<ExtraOutput> CODEC`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `MaterialQuantity[] ignoredFuelSources`  
  _private_
- `MaterialQuantity[] outputs`  
  _private_
- `int perFuelItemsConsumed`  
  _private_
- `int result`
- `return result`
- `ExtraOutput that`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `public ExtraOutput()`
- **ctor** `for(MaterialQuantity mat : this.ignoredFuelSources)`
- **method** `MaterialQuantity[] getOutputs()`  
  _public_
- **method** `int getPerFuelItemsConsumed()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `boolean isIgnoredFuelSource(Item id)`  
  _public_

