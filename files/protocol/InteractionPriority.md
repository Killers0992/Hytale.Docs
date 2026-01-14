# protocol/InteractionPriority.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InteractionPriority.java`

## Types

### class `InteractionPriority`

```java
public class InteractionPriority
```

#### Fields

- `InteractionPriority copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `PrioritySlot key`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `InteractionPriority obj`
- `return obj`
- `InteractionPriority other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `int val`
- `Integer> values`
- `int valuesCount`
- `< valuesCount`
- `int valuesCount`
- `< valuesCount`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `InteractionPriority clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `InteractionPriority deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `dictionaryTooLarge("Values", valuesCount, 4096000)`
- **ctor** `duplicateKey("values", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.values, other.values)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid dictionary count for Values")`
- **ctor** `error("Values exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `for(int i = 0; i < valuesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < valuesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(pos)`
- **ctor** `hash(new Object[] { this.values })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.values != null)`
- **ctor** `if(valuesCount < 0)`
- **ctor** `if(valuesCount > 4096000)`
- **ctor** `if(obj instanceof InteractionPriority)`
- **method** `public InteractionPriority()`
- **method** `public InteractionPriority(@Nullable Map<PrioritySlot, Integer> values)`
- **method** `public InteractionPriority(@Nonnull InteractionPriority other)`
- **method** `new InteractionPriority()`
- **method** `new InteractionPriority()`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Values", valuesCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(valuesCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`

