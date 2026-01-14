# server/core/asset/type/item/config/CraftingRecipe.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/CraftingRecipe.java`

## Types

### class `CraftingRecipe`

```java
public class CraftingRecipe implements JsonAssetWithMap<String, DefaultAssetMap<String, CraftingRecipe>> /* */
```

#### Fields

- `CraftingRecipe>> ASSET_STORE`
- `return ASSET_STORE`
- `BenchRequirement[] benchRequirement`  
  _protected_
- `BenchRequirement[] benchRequirements`
- `CraftingRecipe> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `MaterialQuantity[] EMPTY_OUTPUT`  
  _final_
- `return false`
- `return false`
- `String FIELDCRAFT_REQUIREMENT`  
  _final_
- `String id`  
  _protected_
- `MaterialQuantity[] input`  
  _protected_
- `boolean knowledgeRequired`  
  _protected_
- `MaterialQuantity[] outputs`  
  _protected_
- `com.hypixel.hytale.protocol.CraftingRecipe packet`
- `return packet`
- `MaterialQuantity primaryOutput`  
  _protected_
- `int primaryOutputQuantity`  
  _protected_
- `int requiredMemoriesLevel`  
  _protected_
- `float timeSeconds`  
  _protected_
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CraftingRecipe(MaterialQuantity[] input, MaterialQuantity primaryOutput, MaterialQuantity[] outputs, int outputQuantity, BenchRequirement[] benchRequirement, float timeSeconds, boolean knowledgeRequired, int requiredMemoriesLevel)`
- **method** `public CraftingRecipe(CraftingRecipe other)`
- **ctor** `CraftingRecipe()`
- **method** `protected CraftingRecipe()`
- **ctor** `fail("KnowledgeRequired in recipe can't be set for non crafting recipes")`
- **ctor** `fail("DiagramCrafting in recipe can only have 1 output")`
- **ctor** `for(BenchRequirement benchRequirement : benchRequirements)`
- **ctor** `for(BenchRequirement b : this.benchRequirement)`
- **method** `String generateIdFromItemRecipe(Item item, int i)`  
  _static_
- **method** `CraftingRecipe> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `CraftingRecipe>> getAssetStore()`
- **ctor** `getAssetStore(CraftingRecipe.class)`
- **ctor** `getBenchRequirement()`
- **method** `BenchRequirement[] getBenchRequirement()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `MaterialQuantity[] getInput()`  
  _public_
- **method** `MaterialQuantity[] getOutputs()`  
  _public_
- **method** `MaterialQuantity getPrimaryOutput()`  
  _public_
- **method** `int getRequiredMemoriesLevel()`  
  _public_
- **method** `float getTimeSeconds()`  
  _public_
- **ctor** `if(this.input != null && this.input.length > 0)`
- **ctor** `if(this.outputs != null && this.outputs.length > 0)`
- **ctor** `if(this.benchRequirement != null && this.benchRequirement.length > 0)`
- **method** `boolean isKnowledgeRequired()`  
  _public_
- **method** `boolean isRestrictedByBenchTierLevel(String benchId, int tierLevel)`  
  _public_
- **method** `void processConfig()`  
  _private_
- **method** `com.hypixel.hytale.protocol.CraftingRecipe toPacket(String id)`  
  _public_
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

