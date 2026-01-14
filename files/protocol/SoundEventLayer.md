# protocol/SoundEventLayer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/SoundEventLayer.java`

## Types

### class `SoundEventLayer`

```java
public class SoundEventLayer
```

#### Fields

- `int arrLen`
- `< arrLen`
- `SoundEventLayer copy`
- `return copy`
- `return false`
- `String[] files`  
  _public_
- `int filesCount`
- `< filesCount`
- `int filesCount`
- `< filesCount`
- `int filesSize`
- `int filesVarLen`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean looping`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `SoundEventLayer obj`
- `return obj`
- `SoundEventLayer other`
- `int pos`
- `int pos`
- `int pos`
- `int probability`  
  _public_
- `float probabilityRerollDelay`  
  _public_
- `SoundEventLayerRandomSettings randomSettings`  
  _public_
- `int result`
- `return result`
- `int roundRobinHistorySize`  
  _public_
- `int size`
- `return size`
- `int sl`
- `float startDelay`  
  _public_
- `int strLen`
- `int strLen`
- `int strVarLen`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `float volume`  
  _public_

#### Methods / Constructors

- **ctor** `arrayTooLong("Files", filesCount, 4096000)`
- **ctor** `arrayTooLong("Files", this.files.length, 4096000)`
- **method** `SoundEventLayer clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SoundEventLayer deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 22)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 42 bytes")`
- **ctor** `error("Invalid array count for Files")`
- **ctor** `error("Files exceeds max length 4096000")`
- **ctor** `error("Invalid string length in Files")`
- **ctor** `error("Buffer overflow reading string in Files")`
- **ctor** `for(int i = 0; i < filesCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < filesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 14)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 18)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.volume)`
- **ctor** `hashCode(this.startDelay)`
- **ctor** `hashCode(this.looping)`
- **ctor** `hashCode(this.probability)`
- **ctor** `hashCode(this.probabilityRerollDelay)`
- **ctor** `hashCode(this.roundRobinHistorySize)`
- **ctor** `hashCode(this.randomSettings)`
- **ctor** `if(this.randomSettings != null)`
- **ctor** `if(this.files != null)`
- **ctor** `if(this.files != null)`
- **ctor** `if(filesCount < 0)`
- **ctor** `if(filesCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(obj instanceof SoundEventLayer)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Files", filesCount)`
- **ctor** `negativeLength("files[" + i + "]", strLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(filesCount)`
- **method** `public SoundEventLayer()`
- **method** `public SoundEventLayer(float volume, float startDelay, boolean looping, int probability, float probabilityRerollDelay, int roundRobinHistorySize, @Nullable SoundEventLayerRandomSettings randomSettings, @Nullable String[] files)`
- **method** `public SoundEventLayer(@Nonnull SoundEventLayer other)`
- **method** `new SoundEventLayer()`
- **method** `new SoundEventLayer()`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("files[" + i + "]", strLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.files.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.looping ? 1 : 0)`
- **ctor** `writeFloatLE(this.volume)`
- **ctor** `writeFloatLE(this.startDelay)`
- **ctor** `writeFloatLE(this.probabilityRerollDelay)`
- **ctor** `writeIntLE(this.probability)`
- **ctor** `writeIntLE(this.roundRobinHistorySize)`
- **ctor** `writeVarString(buf, item, 4096000)`
- **ctor** `writeZero(20)`

