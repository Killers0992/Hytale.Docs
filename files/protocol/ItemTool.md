# protocol/ItemTool.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemTool.java`

## Types

### class `ItemTool`

```java
public class ItemTool
```

#### Fields

- `int arrLen`
- `< arrLen`
- `ItemTool copy`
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
- `ItemTool obj`
- `return obj`
- `ItemTool other`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `ItemToolSpec[] specs`  
  _public_
- `int specsCount`
- `< specsCount`
- `int specsCount`
- `< specsCount`
- `int specsSize`
- `int specsVarLen`
- `float speed`  
  _public_
- `ValidationResult structResult`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Specs", specsCount, 4096000)`
- **ctor** `arrayTooLong("Specs", this.specs.length, 4096000)`
- **method** `ItemTool clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `ItemTool deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid array count for Specs")`
- **ctor** `error("Specs exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < specsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < specsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.speed)`
- **ctor** `if(this.specs != null)`
- **ctor** `if(this.specs != null)`
- **ctor** `if(specsCount < 0)`
- **ctor** `if(specsCount > 4096000)`
- **ctor** `if(obj instanceof ItemTool)`
- **method** `public ItemTool()`
- **method** `public ItemTool(@Nullable ItemToolSpec[] specs, float speed)`
- **method** `public ItemTool(@Nonnull ItemTool other)`
- **method** `new ItemTool()`
- **method** `new ItemTool()`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Specs", specsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(specsCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.specs.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.speed)`

