# protocol/HorizontalSelector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/HorizontalSelector.java`

## Types

### class `HorizontalSelector`

```java
public class HorizontalSelector extends Selector /* */
```

#### Fields

- `HorizontalSelector copy`
- `return copy`
- `HorizontalSelectorDirection direction`  
  _public_
- `float endDistance`  
  _public_
- `float extendBottom`  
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
- `HorizontalSelector obj`
- `return obj`
- `HorizontalSelector other`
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
- `float yawLength`  
  _public_
- `float yawStartOffset`  
  _public_

#### Methods / Constructors

- **method** `HorizontalSelector clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `HorizontalSelector deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 34 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **ctor** `getFloatLE(offset + 16)`
- **ctor** `getFloatLE(offset + 20)`
- **ctor** `getFloatLE(offset + 24)`
- **ctor** `getFloatLE(offset + 28)`
- **method** `int hashCode()`  
  _public_
- **method** `public HorizontalSelector(float extendTop, float extendBottom, float yawLength, float yawStartOffset, float pitchOffset, float rollOffset, float startDistance, float endDistance, @Nonnull HorizontalSelectorDirection direction, boolean testLineOfSight)`
- **method** `public HorizontalSelector(@Nonnull HorizontalSelector other)`
- **method** `new HorizontalSelector()`
- **method** `new HorizontalSelector()`
- **method** `public HorizontalSelector()`
- **ctor** `if(obj instanceof HorizontalSelector)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.testLineOfSight ? 1 : 0)`
- **ctor** `writeFloatLE(this.extendTop)`
- **ctor** `writeFloatLE(this.extendBottom)`
- **ctor** `writeFloatLE(this.yawLength)`
- **ctor** `writeFloatLE(this.yawStartOffset)`
- **ctor** `writeFloatLE(this.pitchOffset)`
- **ctor** `writeFloatLE(this.rollOffset)`
- **ctor** `writeFloatLE(this.startDistance)`
- **ctor** `writeFloatLE(this.endDistance)`
- **ctor** `writerIndex()`

