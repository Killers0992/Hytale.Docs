# server/core/asset/type/blocktype/config/bench/BenchUpgradeRequirement.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/bench/BenchUpgradeRequirement.java`

## Types

### class `BenchUpgradeRequirement`

```java
public class BenchUpgradeRequirement implements NetworkSerializable<BenchUpgradeRequirement> /* */
```

#### Fields

- `BuilderCodec<BenchUpgradeRequirement> CODEC`  
  _final_
- `int i`
- `MaterialQuantity[] input`  
  _protected_
- `BenchUpgradeRequirement packet`
- `return packet`
- `float timeSeconds`  
  _protected_

#### Methods / Constructors

- **method** `public BenchUpgradeRequirement(MaterialQuantity[] input, float timeSeconds)`
- **method** `protected BenchUpgradeRequirement()`
- **method** `new BenchUpgradeRequirement()`
- **ctor** `build()`
- **ctor** `for(int i = 0; i < this.input.length; i++)`
- **method** `MaterialQuantity[] getInput()`  
  _public_
- **method** `float getTimeSeconds()`  
  _public_
- **ctor** `if(this.input != null && this.input.length > 0)`
- **method** `BenchUpgradeRequirement toPacket()`  
  _public_
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

