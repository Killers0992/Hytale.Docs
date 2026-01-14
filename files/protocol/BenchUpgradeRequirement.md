# protocol/BenchUpgradeRequirement.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BenchUpgradeRequirement.java`

## Types

### class `BenchUpgradeRequirement`

```java
public class BenchUpgradeRequirement
```

#### Fields

- `int arrLen`
- `< arrLen`
- `BenchUpgradeRequirement copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `MaterialQuantity[] material`  
  _public_
- `int materialCount`
- `< materialCount`
- `int materialCount`
- `< materialCount`
- `int materialSize`
- `int materialVarLen`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `BenchUpgradeRequirement obj`
- `return obj`
- `BenchUpgradeRequirement other`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `ValidationResult structResult`
- `double timeSeconds`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Material", materialCount, 4096000)`
- **ctor** `arrayTooLong("Material", this.material.length, 4096000)`
- **method** `public BenchUpgradeRequirement()`
- **method** `public BenchUpgradeRequirement(@Nullable MaterialQuantity[] material, double timeSeconds)`
- **method** `public BenchUpgradeRequirement(@Nonnull BenchUpgradeRequirement other)`
- **method** `new BenchUpgradeRequirement()`
- **method** `new BenchUpgradeRequirement()`
- **method** `BenchUpgradeRequirement clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `BenchUpgradeRequirement deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid array count for Material")`
- **ctor** `error("Material exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < materialCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < materialCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getDoubleLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.timeSeconds)`
- **ctor** `if(this.material != null)`
- **ctor** `if(this.material != null)`
- **ctor** `if(materialCount < 0)`
- **ctor** `if(materialCount > 4096000)`
- **ctor** `if(obj instanceof BenchUpgradeRequirement)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Material", materialCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(materialCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.material.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeDoubleLE(this.timeSeconds)`

