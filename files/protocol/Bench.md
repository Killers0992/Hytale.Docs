# protocol/Bench.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Bench.java`

## Types

### class `Bench`

```java
public class Bench
```

#### Fields

- `int arrLen`
- `< arrLen`
- `BenchTierLevel[] benchTierLevels`  
  _public_
- `int benchTierLevelsCount`
- `< benchTierLevelsCount`
- `int benchTierLevelsCount`
- `< benchTierLevelsCount`
- `int benchTierLevelsSize`
- `int benchTierLevelsVarLen`
- `Bench copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `Bench obj`
- `return obj`
- `Bench other`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `ValidationResult structResult`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("BenchTierLevels", benchTierLevelsCount, 4096000)`
- **ctor** `arrayTooLong("BenchTierLevels", this.benchTierLevels.length, 4096000)`
- **method** `public Bench()`
- **method** `public Bench(@Nullable BenchTierLevel[] benchTierLevels)`
- **method** `public Bench(@Nonnull Bench other)`
- **method** `new Bench()`
- **method** `new Bench()`
- **method** `Bench clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `Bench deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for BenchTierLevels")`
- **ctor** `error("BenchTierLevels exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < benchTierLevelsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < benchTierLevelsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.benchTierLevels != null)`
- **ctor** `if(this.benchTierLevels != null)`
- **ctor** `if(benchTierLevelsCount < 0)`
- **ctor** `if(benchTierLevelsCount > 4096000)`
- **ctor** `if(obj instanceof Bench)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("BenchTierLevels", benchTierLevelsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(benchTierLevelsCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.benchTierLevels.length)`
- **ctor** `writeByte(nullBits)`

