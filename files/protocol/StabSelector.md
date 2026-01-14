# protocol/StabSelector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/StabSelector.java`

## Types

### class `StabSelector`

```java
public class StabSelector extends Selector /* */
```

#### Fields

- `StabSelector copy`
- `return copy`
- `float endDistance`  
  _public_
- `float extendBottom`  
  _public_
- `float extendLeft`  
  _public_
- `float extendRight`  
  _public_
- `float extendTop`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `StabSelector obj`
- `return obj`
- `StabSelector other`
- `float pitchOffset`  
  _public_
- `float rollOffset`  
  _public_
- `float startDistance`  
  _public_
- `int startPos`
- `boolean testLineOfSight`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `float yawOffset`  
  _public_

#### Methods / Constructors

- **method** `StabSelector clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `StabSelector deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 37 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **ctor** `getFloatLE(offset + 16)`
- **ctor** `getFloatLE(offset + 20)`
- **ctor** `getFloatLE(offset + 24)`
- **ctor** `getFloatLE(offset + 28)`
- **ctor** `getFloatLE(offset + 32)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof StabSelector)`
- **ctor** `return(this.extendTop == other.extendTop && this.extendBottom == other.extendBottom && this.extendLeft == other.extendLeft && this.extendRight == other.extendRight && this.yawOffset == other.yawOffset && this.pitchOffset == other.pitchOffset && this.rollOffset == other.rollOffset && this.startDistance == other.startDistance && this.endDistance == other.endDistance && this.testLineOfSight == other.testLineOfSight)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public StabSelector()`
- **method** `public StabSelector(float extendTop, float extendBottom, float extendLeft, float extendRight, float yawOffset, float pitchOffset, float rollOffset, float startDistance, float endDistance, boolean testLineOfSight)`
- **method** `public StabSelector(@Nonnull StabSelector other)`
- **method** `new StabSelector()`
- **method** `new StabSelector()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.testLineOfSight ? 1 : 0)`
- **ctor** `writeFloatLE(this.extendTop)`
- **ctor** `writeFloatLE(this.extendBottom)`
- **ctor** `writeFloatLE(this.extendLeft)`
- **ctor** `writeFloatLE(this.extendRight)`
- **ctor** `writeFloatLE(this.yawOffset)`
- **ctor** `writeFloatLE(this.pitchOffset)`
- **ctor** `writeFloatLE(this.rollOffset)`
- **ctor** `writeFloatLE(this.startDistance)`
- **ctor** `writeFloatLE(this.endDistance)`
- **ctor** `writerIndex()`

