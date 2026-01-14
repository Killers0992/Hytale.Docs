# protocol/AssetIconProperties.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/AssetIconProperties.java`

## Types

### class `AssetIconProperties`

```java
public class AssetIconProperties
```

#### Fields

- `AssetIconProperties copy`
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
- `AssetIconProperties obj`
- `return obj`
- `AssetIconProperties other`
- `Vector3f rotation`  
  _public_
- `float scale`  
  _public_
- `Vector2f translation`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public AssetIconProperties()`
- **method** `public AssetIconProperties(float scale, @Nullable Vector2f translation, @Nullable Vector3f rotation)`
- **method** `public AssetIconProperties(@Nonnull AssetIconProperties other)`
- **method** `new AssetIconProperties()`
- **method** `new AssetIconProperties()`
- **method** `AssetIconProperties clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `AssetIconProperties deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **ctor** `deserialize(buf, offset + 13)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 25 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.translation != null)`
- **ctor** `if(this.rotation != null)`
- **ctor** `if(obj instanceof AssetIconProperties)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.scale)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(12)`

