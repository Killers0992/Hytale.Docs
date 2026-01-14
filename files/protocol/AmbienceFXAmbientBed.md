# protocol/AmbienceFXAmbientBed.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AmbienceFXAmbientBed.java`

## Types

### class `AmbienceFXAmbientBed`

```java
public class AmbienceFXAmbientBed
```

#### Fields

- `AmbienceFXAmbientBed copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `AmbienceFXAmbientBed obj`
- `return obj`
- `AmbienceFXAmbientBed other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `String track`  
  _public_
- `int trackLen`
- `int trackLen`
- `int trackVarLen`
- `AmbienceTransitionSpeed transitionSpeed`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `float volume`  
  _public_

#### Methods / Constructors

- **method** `public AmbienceFXAmbientBed(@Nullable String track, float volume, @Nonnull AmbienceTransitionSpeed transitionSpeed)`
- **method** `public AmbienceFXAmbientBed(@Nonnull AmbienceFXAmbientBed other)`
- **method** `new AmbienceFXAmbientBed()`
- **method** `new AmbienceFXAmbientBed()`
- **method** `public AmbienceFXAmbientBed()`
- **method** `AmbienceFXAmbientBed clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AmbienceFXAmbientBed deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid string length for Track")`
- **ctor** `error("Track exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Track")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(trackLen < 0)`
- **ctor** `if(trackLen > 4096000)`
- **ctor** `if(obj instanceof AmbienceFXAmbientBed)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Track", trackLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.track)`
- **ctor** `stringTooLong("Track", trackLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.volume)`
- **ctor** `writeVarString(buf, this.track, 4096000)`

