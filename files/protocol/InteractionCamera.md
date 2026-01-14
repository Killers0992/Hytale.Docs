# protocol/InteractionCamera.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InteractionCamera.java`

## Types

### class `InteractionCamera`

```java
public class InteractionCamera
```

#### Fields

- `InteractionCamera copy`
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
- `InteractionCamera obj`
- `return obj`
- `InteractionCamera other`
- `Vector3f position`  
  _public_
- `Direction rotation`  
  _public_
- `float time`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `InteractionCamera clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `InteractionCamera deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **ctor** `deserialize(buf, offset + 17)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 29 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.position != null)`
- **ctor** `if(this.rotation != null)`
- **ctor** `if(obj instanceof InteractionCamera)`
- **method** `public InteractionCamera()`
- **method** `public InteractionCamera(float time, @Nullable Vector3f position, @Nullable Direction rotation)`
- **method** `public InteractionCamera(@Nonnull InteractionCamera other)`
- **method** `new InteractionCamera()`
- **method** `new InteractionCamera()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.time)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

