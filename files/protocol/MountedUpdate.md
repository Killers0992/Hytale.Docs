# protocol/MountedUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/MountedUpdate.java`

## Types

### class `MountedUpdate`

```java
public class MountedUpdate
```

#### Fields

- `Vector3f attachmentOffset`  
  _public_
- `BlockMount block`  
  _public_
- `MountController controller`  
  _public_
- `MountedUpdate copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int mountedToEntity`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `MountedUpdate obj`
- `return obj`
- `MountedUpdate other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `MountedUpdate clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `MountedUpdate deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **ctor** `deserialize(buf, offset + 18)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 48 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.attachmentOffset != null)`
- **ctor** `if(this.block != null)`
- **ctor** `if(obj instanceof MountedUpdate)`
- **method** `public MountedUpdate(int mountedToEntity, @Nullable Vector3f attachmentOffset, @Nonnull MountController controller, @Nullable BlockMount block)`
- **method** `public MountedUpdate(@Nonnull MountedUpdate other)`
- **method** `new MountedUpdate()`
- **method** `new MountedUpdate()`
- **method** `public MountedUpdate()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.mountedToEntity)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(30)`

