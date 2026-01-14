# protocol/InitialVelocity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InitialVelocity.java`

## Types

### class `InitialVelocity`

```java
public class InitialVelocity
```

#### Fields

- `InitialVelocity copy`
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
- `InitialVelocity obj`
- `return obj`
- `InitialVelocity other`
- `Rangef pitch`  
  _public_
- `Rangef speed`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `Rangef yaw`  
  _public_

#### Methods / Constructors

- **method** `InitialVelocity clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `InitialVelocity deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 9)`
- **ctor** `deserialize(buf, offset + 17)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 25 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.yaw, this.pitch, this.speed })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.yaw != null)`
- **ctor** `if(this.pitch != null)`
- **ctor** `if(this.speed != null)`
- **ctor** `if(obj instanceof InitialVelocity)`
- **method** `public InitialVelocity()`
- **method** `public InitialVelocity(@Nullable Rangef yaw, @Nullable Rangef pitch, @Nullable Rangef speed)`
- **method** `public InitialVelocity(@Nonnull InitialVelocity other)`
- **method** `new InitialVelocity()`
- **method** `new InitialVelocity()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`
- **ctor** `writeZero(8)`

