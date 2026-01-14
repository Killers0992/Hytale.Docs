# server/core/asset/type/blocktype/config/bench/BenchTierLevel.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/bench/BenchTierLevel.java`

## Types

### class `BenchTierLevel`

```java
public class BenchTierLevel implements NetworkSerializable<BenchTierLevel> /* */
```

#### Fields

- `BuilderCodec<BenchTierLevel> CODEC`  
  _final_
- `float craftingTimeReductionModifier`  
  _protected_
- `int extraInputSlot`  
  _protected_
- `int extraOutputSlot`  
  _protected_
- `BenchTierLevel packet`
- `return packet`
- `BenchUpgradeRequirement upgradeRequirement`  
  _protected_

#### Methods / Constructors

- **method** `public BenchTierLevel(BenchUpgradeRequirement upgradeRequirement, float craftingTimeReductionModifier, int extraInputSlot, int extraOutputSlot)`
- **method** `protected BenchTierLevel()`
- **method** `new BenchTierLevel()`
- **ctor** `build()`
- **method** `float getCraftingTimeReductionModifier()`  
  _public_
- **method** `int getExtraInputSlot()`  
  _public_
- **method** `int getExtraOutputSlot()`  
  _public_
- **method** `BenchUpgradeRequirement getUpgradeRequirement()`  
  _public_
- **ctor** `if(this.upgradeRequirement != null)`
- **method** `BenchTierLevel toPacket()`  
  _public_
- **ctor** `toPacket()`

