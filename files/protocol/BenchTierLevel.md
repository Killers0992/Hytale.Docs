# protocol/BenchTierLevel.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BenchTierLevel.java`

## Types

### class `BenchTierLevel`

```java
public class BenchTierLevel
```

#### Fields

- `BenchUpgradeRequirement benchUpgradeRequirement`  
  _public_
- `ValidationResult benchUpgradeRequirementResult`
- `BenchTierLevel copy`
- `return copy`
- `double craftingTimeReductionModifier`  
  _public_
- `int extraInputSlot`  
  _public_
- `int extraOutputSlot`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `BenchTierLevel obj`
- `return obj`
- `BenchTierLevel other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BenchTierLevel()`
- **method** `public BenchTierLevel(@Nullable BenchUpgradeRequirement benchUpgradeRequirement, double craftingTimeReductionModifier, int extraInputSlot, int extraOutputSlot)`
- **method** `public BenchTierLevel(@Nonnull BenchTierLevel other)`
- **method** `new BenchTierLevel()`
- **method** `new BenchTierLevel()`
- **method** `BenchTierLevel clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `BenchTierLevel deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 17 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getDoubleLE(offset + 1)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BenchTierLevel)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeDoubleLE(this.craftingTimeReductionModifier)`
- **ctor** `writeIntLE(this.extraInputSlot)`
- **ctor** `writeIntLE(this.extraOutputSlot)`

