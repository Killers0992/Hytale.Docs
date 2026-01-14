# protocol/packets/interface_/EditorSelection.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/EditorSelection.java`

## Types

### class `EditorSelection`

```java
public class EditorSelection
```

#### Fields

- `EditorSelection copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int maxX`  
  _public_
- `int maxY`  
  _public_
- `int maxZ`  
  _public_
- `int minX`  
  _public_
- `int minY`  
  _public_
- `int minZ`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `EditorSelection obj`
- `return obj`
- `EditorSelection other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `EditorSelection clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `EditorSelection deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `public EditorSelection()`
- **method** `public EditorSelection(int minX, int minY, int minZ, int maxX, int maxY, int maxZ)`
- **method** `public EditorSelection(@Nonnull EditorSelection other)`
- **method** `new EditorSelection()`
- **method** `new EditorSelection()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 24 bytes")`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **ctor** `getIntLE(offset + 16)`
- **ctor** `getIntLE(offset + 20)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof EditorSelection)`
- **ctor** `return(this.minX == other.minX && this.minY == other.minY && this.minZ == other.minZ && this.maxX == other.maxX && this.maxY == other.maxY && this.maxZ == other.maxZ)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.minX)`
- **ctor** `writeIntLE(this.minY)`
- **ctor** `writeIntLE(this.minZ)`
- **ctor** `writeIntLE(this.maxX)`
- **ctor** `writeIntLE(this.maxY)`
- **ctor** `writeIntLE(this.maxZ)`

