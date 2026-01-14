# protocol/ExtraResources.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ExtraResources.java`

## Types

### class `ExtraResources`

```java
public class ExtraResources
```

#### Fields

- `int arrLen`
- `< arrLen`
- `ExtraResources copy`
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
- `ExtraResources obj`
- `return obj`
- `ExtraResources other`
- `int pos`
- `int pos`
- `int pos`
- `ItemQuantity[] resources`  
  _public_
- `int resourcesCount`
- `< resourcesCount`
- `int resourcesCount`
- `< resourcesCount`
- `int resourcesSize`
- `int resourcesVarLen`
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

- **ctor** `arrayTooLong("Resources", resourcesCount, 4096000)`
- **ctor** `arrayTooLong("Resources", this.resources.length, 4096000)`
- **method** `ExtraResources clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `ExtraResources deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for Resources")`
- **ctor** `error("Resources exceeds max length 4096000")`
- **method** `public ExtraResources()`
- **method** `public ExtraResources(@Nullable ItemQuantity[] resources)`
- **method** `public ExtraResources(@Nonnull ExtraResources other)`
- **method** `new ExtraResources()`
- **method** `new ExtraResources()`
- **ctor** `for(int i = 0; i < resourcesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < resourcesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.resources != null)`
- **ctor** `if(this.resources != null)`
- **ctor** `if(resourcesCount < 0)`
- **ctor** `if(resourcesCount > 4096000)`
- **ctor** `if(obj instanceof ExtraResources)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Resources", resourcesCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(resourcesCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.resources.length)`
- **ctor** `writeByte(nullBits)`

