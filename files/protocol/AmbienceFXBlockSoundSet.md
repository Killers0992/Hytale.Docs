# protocol/AmbienceFXBlockSoundSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AmbienceFXBlockSoundSet.java`

## Types

### class `AmbienceFXBlockSoundSet`

```java
public class AmbienceFXBlockSoundSet
```

#### Fields

- `int blockSoundSetIndex`  
  _public_
- `AmbienceFXBlockSoundSet copy`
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
- `AmbienceFXBlockSoundSet obj`
- `return obj`
- `AmbienceFXBlockSoundSet other`
- `Rangef percent`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AmbienceFXBlockSoundSet()`
- **method** `public AmbienceFXBlockSoundSet(int blockSoundSetIndex, @Nullable Rangef percent)`
- **method** `public AmbienceFXBlockSoundSet(@Nonnull AmbienceFXBlockSoundSet other)`
- **method** `new AmbienceFXBlockSoundSet()`
- **method** `new AmbienceFXBlockSoundSet()`
- **method** `AmbienceFXBlockSoundSet clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AmbienceFXBlockSoundSet deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.percent != null)`
- **ctor** `if(obj instanceof AmbienceFXBlockSoundSet)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.blockSoundSetIndex)`
- **ctor** `writeZero(8)`

