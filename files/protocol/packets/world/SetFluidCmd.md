# protocol/packets/world/SetFluidCmd.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/SetFluidCmd.java`

## Types

### class `SetFluidCmd`

```java
public class SetFluidCmd
```

#### Fields

- `SetFluidCmd copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int fluidId`  
  _public_
- `byte fluidLevel`  
  _public_
- `short index`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SetFluidCmd obj`
- `return obj`
- `SetFluidCmd other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetFluidCmd clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetFluidCmd deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 7 bytes")`
- **ctor** `getByte(offset + 6)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getShortLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetFluidCmd)`
- **ctor** `return(this.index == other.index && this.fluidId == other.fluidId && this.fluidLevel == other.fluidLevel)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetFluidCmd()`
- **method** `public SetFluidCmd(short index, int fluidId, byte fluidLevel)`
- **method** `public SetFluidCmd(@Nonnull SetFluidCmd other)`
- **method** `new SetFluidCmd()`
- **method** `new SetFluidCmd()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.fluidLevel)`
- **ctor** `writeIntLE(this.fluidId)`
- **ctor** `writeShortLE(this.index)`

