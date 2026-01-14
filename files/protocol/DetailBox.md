# protocol/DetailBox.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/DetailBox.java`

## Types

### class `DetailBox`

```java
public class DetailBox
```

#### Fields

- `Hitbox box`  
  _public_
- `DetailBox copy`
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
- `DetailBox obj`
- `return obj`
- `Vector3f offset`  
  _public_
- `DetailBox other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `DetailBox clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `DetailBox deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 13)`
- **method** `public DetailBox()`
- **method** `public DetailBox(@Nullable Vector3f offset, @Nullable Hitbox box)`
- **method** `public DetailBox(@Nonnull DetailBox other)`
- **method** `new DetailBox()`
- **method** `new DetailBox()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 37 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.offset, this.box })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.offset != null)`
- **ctor** `if(this.box != null)`
- **ctor** `if(obj instanceof DetailBox)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(24)`

