# protocol/packets/interface_/FluidChange.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/FluidChange.java`

## Types

### class `FluidChange`

```java
public class FluidChange
```

#### Fields

- `FluidChange copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int fluidId`  
  _public_
- `byte fluidLevel`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `FluidChange obj`
- `return obj`
- `FluidChange other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int x`  
  _public_
- `int y`  
  _public_
- `int z`  
  _public_

#### Methods / Constructors

- **method** `FluidChange clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `FluidChange deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 17 bytes")`
- **method** `public FluidChange()`
- **method** `public FluidChange(int x, int y, int z, int fluidId, byte fluidLevel)`
- **method** `public FluidChange(@Nonnull FluidChange other)`
- **method** `new FluidChange()`
- **method** `new FluidChange()`
- **ctor** `getByte(offset + 16)`
- **ctor** `getIntLE(offset + 0)`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof FluidChange)`
- **ctor** `return(this.x == other.x && this.y == other.y && this.z == other.z && this.fluidId == other.fluidId && this.fluidLevel == other.fluidLevel)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.fluidLevel)`
- **ctor** `writeIntLE(this.x)`
- **ctor** `writeIntLE(this.y)`
- **ctor** `writeIntLE(this.z)`
- **ctor** `writeIntLE(this.fluidId)`

