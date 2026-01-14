# protocol/SelectedHitEntity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/SelectedHitEntity.java`

## Types

### class `SelectedHitEntity`

```java
public class SelectedHitEntity
```

#### Fields

- `Direction bodyRotation`  
  _public_
- `SelectedHitEntity copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Vector3f hitLocation`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int networkId`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `SelectedHitEntity obj`
- `return obj`
- `SelectedHitEntity other`
- `Position position`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SelectedHitEntity clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SelectedHitEntity deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **ctor** `deserialize(buf, offset + 17)`
- **ctor** `deserialize(buf, offset + 41)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 53 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.hitLocation != null)`
- **ctor** `if(this.position != null)`
- **ctor** `if(this.bodyRotation != null)`
- **ctor** `if(obj instanceof SelectedHitEntity)`
- **method** `public SelectedHitEntity()`
- **method** `public SelectedHitEntity(int networkId, @Nullable Vector3f hitLocation, @Nullable Position position, @Nullable Direction bodyRotation)`
- **method** `public SelectedHitEntity(@Nonnull SelectedHitEntity other)`
- **method** `new SelectedHitEntity()`
- **method** `new SelectedHitEntity()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.networkId)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(24)`
- **ctor** `writeZero(12)`

