# protocol/ModelTexture.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ModelTexture.java`

## Types

### class `ModelTexture`

```java
public class ModelTexture
```

#### Fields

- `ModelTexture copy`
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
- `ModelTexture obj`
- `return obj`
- `ModelTexture other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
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
- `float weight`  
  _public_

#### Methods / Constructors

- **method** `ModelTexture clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ModelTexture deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid string length for Texture")`
- **ctor** `error("Texture exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Texture")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(textureLen < 0)`
- **ctor** `if(textureLen > 4096000)`
- **ctor** `if(obj instanceof ModelTexture)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **method** `public ModelTexture()`
- **method** `public ModelTexture(@Nullable String texture, float weight)`
- **method** `public ModelTexture(@Nonnull ModelTexture other)`
- **method** `new ModelTexture()`
- **method** `new ModelTexture()`
- **ctor** `negativeLength("Texture", textureLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.texture)`
- **ctor** `stringTooLong("Texture", textureLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.weight)`
- **ctor** `writeVarString(buf, this.texture, 4096000)`

