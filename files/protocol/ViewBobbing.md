# protocol/ViewBobbing.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ViewBobbing.java`

## Types

### class `ViewBobbing`

```java
public class ViewBobbing
```

#### Fields

- `ViewBobbing copy`
- `return copy`
- `return false`
- `CameraShakeConfig firstPerson`  
  _public_
- `ValidationResult firstPersonResult`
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
- `ViewBobbing obj`
- `return obj`
- `ViewBobbing other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `ViewBobbing clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `ViewBobbing deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.firstPerson, other.firstPerson)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.firstPerson })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ViewBobbing)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **method** `public ViewBobbing()`
- **method** `public ViewBobbing(@Nullable CameraShakeConfig firstPerson)`
- **method** `public ViewBobbing(@Nonnull ViewBobbing other)`
- **method** `new ViewBobbing()`
- **method** `new ViewBobbing()`
- **ctor** `writeByte(nullBits)`

