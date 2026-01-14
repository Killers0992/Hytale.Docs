# protocol/ItemReticle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ItemReticle.java`

## Types

### class `ItemReticle`

```java
public class ItemReticle
```

#### Fields

- `int arrLen`
- `< arrLen`
- `ItemReticle copy`
- `return copy`
- `float duration`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean hideBase`  
  _public_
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
- `ItemReticle obj`
- `return obj`
- `ItemReticle other`
- `String[] parts`  
  _public_
- `int partsCount`
- `< partsCount`
- `int partsCount`
- `< partsCount`
- `int partsSize`
- `int partsVarLen`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int strLen`
- `int strLen`
- `int strVarLen`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Parts", partsCount, 4096000)`
- **ctor** `arrayTooLong("Parts", this.parts.length, 4096000)`
- **method** `ItemReticle clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ItemReticle deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid array count for Parts")`
- **ctor** `error("Parts exceeds max length 4096000")`
- **ctor** `error("Invalid string length in Parts")`
- **ctor** `error("Buffer overflow reading string in Parts")`
- **ctor** `for(int i = 0; i < partsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < partsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 2)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.hideBase)`
- **ctor** `hashCode(this.duration)`
- **ctor** `if(this.parts != null)`
- **ctor** `if(this.parts != null)`
- **ctor** `if(partsCount < 0)`
- **ctor** `if(partsCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(obj instanceof ItemReticle)`
- **method** `public ItemReticle()`
- **method** `public ItemReticle(boolean hideBase, @Nullable String[] parts, float duration)`
- **method** `public ItemReticle(@Nonnull ItemReticle other)`
- **method** `new ItemReticle()`
- **method** `new ItemReticle()`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Parts", partsCount)`
- **ctor** `negativeLength("parts[" + i + "]", strLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(partsCount)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("parts[" + i + "]", strLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.parts.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.hideBase ? 1 : 0)`
- **ctor** `writeFloatLE(this.duration)`
- **ctor** `writeVarString(buf, item, 4096000)`

