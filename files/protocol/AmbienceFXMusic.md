# protocol/AmbienceFXMusic.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AmbienceFXMusic.java`

## Types

### class `AmbienceFXMusic`

```java
public class AmbienceFXMusic
```

#### Fields

- `int arrLen`
- `< arrLen`
- `AmbienceFXMusic copy`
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
- `AmbienceFXMusic obj`
- `return obj`
- `AmbienceFXMusic other`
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
- `String[] tracks`  
  _public_
- `int tracksCount`
- `< tracksCount`
- `int tracksCount`
- `< tracksCount`
- `int tracksSize`
- `int tracksVarLen`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `float volume`  
  _public_

#### Methods / Constructors

- **method** `public AmbienceFXMusic()`
- **method** `public AmbienceFXMusic(@Nullable String[] tracks, float volume)`
- **method** `public AmbienceFXMusic(@Nonnull AmbienceFXMusic other)`
- **method** `new AmbienceFXMusic()`
- **method** `new AmbienceFXMusic()`
- **ctor** `arrayTooLong("Tracks", tracksCount, 4096000)`
- **ctor** `arrayTooLong("Tracks", this.tracks.length, 4096000)`
- **method** `AmbienceFXMusic clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AmbienceFXMusic deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid array count for Tracks")`
- **ctor** `error("Tracks exceeds max length 4096000")`
- **ctor** `error("Invalid string length in Tracks")`
- **ctor** `error("Buffer overflow reading string in Tracks")`
- **ctor** `for(int i = 0; i < tracksCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < tracksCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.volume)`
- **ctor** `if(this.tracks != null)`
- **ctor** `if(this.tracks != null)`
- **ctor** `if(tracksCount < 0)`
- **ctor** `if(tracksCount > 4096000)`
- **ctor** `if(strLen < 0)`
- **ctor** `if(obj instanceof AmbienceFXMusic)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Tracks", tracksCount)`
- **ctor** `negativeLength("tracks[" + i + "]", strLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(tracksCount)`
- **ctor** `stringSize(elem)`
- **ctor** `stringTooLong("tracks[" + i + "]", strLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.tracks.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.volume)`
- **ctor** `writeVarString(buf, item, 4096000)`

