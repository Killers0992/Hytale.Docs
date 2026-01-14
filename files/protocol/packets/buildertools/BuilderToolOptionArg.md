# protocol/packets/buildertools/BuilderToolOptionArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolOptionArg.java`

## Types

### class `BuilderToolOptionArg`

```java
public class BuilderToolOptionArg
```

#### Fields

- `int arrLen`
- `< arrLen`
- `BuilderToolOptionArg copy`
- `return copy`
- `int defaultLen`
- `int defaultOffset`
- `String defaultValue`  
  _public_
- `int defaultValueLen`
- `int defaultValueOffsetSlot`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `BuilderToolOptionArg obj`
- `return obj`
- `String[] options`  
  _public_
- `int optionsCount`
- `< optionsCount`
- `int optionsCount`
- `< optionsCount`
- `int optionsOffset`
- `int optionsOffsetSlot`
- `int optionsSize`
- `BuilderToolOptionArg other`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `int strLen`
- `int strLen`
- `int strVarLen`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("Options", optionsCount, 4096000)`
- **ctor** `arrayTooLong("Options", this.options.length, 4096000)`
- **method** `public BuilderToolOptionArg()`
- **method** `public BuilderToolOptionArg(@Nullable String defaultValue, @Nullable String[] options)`
- **method** `public BuilderToolOptionArg(@Nonnull BuilderToolOptionArg other)`
- **method** `new BuilderToolOptionArg()`
- **method** `new BuilderToolOptionArg()`
- **method** `BuilderToolOptionArg clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolOptionArg deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 9 bytes")`
- **ctor** `error("Invalid offset for Default")`
- **ctor** `error("Offset out of bounds for Default")`
- **ctor** `error("Invalid string length for Default")`
- **ctor** `error("Default exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Default")`
- **ctor** `error("Invalid offset for Options")`
- **ctor** `error("Offset out of bounds for Options")`
- **ctor** `error("Invalid array count for Options")`
- **ctor** `error("Options exceeds max length 4096000")`
- **ctor** `error("Invalid string length in Options")`
- **ctor** `error("Buffer overflow reading string in Options")`
- **ctor** `for(int i = 0; i < optionsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < optionsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.defaultValue)`
- **ctor** `if(this.defaultValue != null)`
- **ctor** `if(this.options != null)`
- **ctor** `if(this.options != null)`
- **ctor** `if(defaultOffset < 0)`
- **ctor** `if(defaultLen < 0)`
- **ctor** `if(defaultLen > 4096000)`
- **ctor** `if(optionsOffset < 0)`
- **ctor** `if(optionsCount < 0)`
- **ctor** `if(optionsCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(obj instanceof BuilderToolOptionArg)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, elemPos)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Default", defaultValueLen)`
- **ctor** `negativeLength("Options", optionsCount)`
- **ctor** `negativeLength("options[" + i + "]", strLen)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, elemPos)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, elemPos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(defaultValueOffsetSlot, -1)`
- **ctor** `setIntLE(optionsOffsetSlot, -1)`
- **ctor** `stringSize(this.defaultValue)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("Default", defaultValueLen, 4096000)`
- **ctor** `stringTooLong("options[" + i + "]", strLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.options.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.defaultValue, 4096000)`
- **ctor** `writeVarString(buf, item, 4096000)`

