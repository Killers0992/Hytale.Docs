# protocol/UVMotion.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/UVMotion.java`

## Types

### class `UVMotion`

```java
public class UVMotion
```

#### Fields

- `boolean addRandomUVOffset`  
  _public_
- `UVMotion copy`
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
- `UVMotion obj`
- `return obj`
- `UVMotion other`
- `int pos`
- `int pos`
- `int pos`
- `float scale`  
  _public_
- `int size`
- `return size`
- `int sl`
- `float speedX`  
  _public_
- `float speedY`  
  _public_
- `float strength`  
  _public_
- `UVMotionCurveType strengthCurveType`  
  _public_
- `String texture`  
  _public_
- `int textureLen`
- `int textureLen`
- `int textureVarLen`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UVMotion clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UVMotion deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 19 bytes")`
- **ctor** `error("Invalid string length for Texture")`
- **ctor** `error("Texture exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Texture")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 2)`
- **ctor** `getFloatLE(offset + 6)`
- **ctor** `getFloatLE(offset + 10)`
- **ctor** `getFloatLE(offset + 14)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(textureLen < 0)`
- **ctor** `if(textureLen > 4096000)`
- **ctor** `if(obj instanceof UVMotion)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Texture", textureLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.texture)`
- **ctor** `stringTooLong("Texture", textureLen, 4096000)`
- **method** `public UVMotion(@Nullable String texture, boolean addRandomUVOffset, float speedX, float speedY, float scale, float strength, @Nonnull UVMotionCurveType strengthCurveType)`
- **method** `public UVMotion(@Nonnull UVMotion other)`
- **method** `new UVMotion()`
- **method** `new UVMotion()`
- **method** `public UVMotion()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.addRandomUVOffset ? 1 : 0)`
- **ctor** `writeFloatLE(this.speedX)`
- **ctor** `writeFloatLE(this.speedY)`
- **ctor** `writeFloatLE(this.scale)`
- **ctor** `writeFloatLE(this.strength)`
- **ctor** `writeVarString(buf, this.texture, 4096000)`

