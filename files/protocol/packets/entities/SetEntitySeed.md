# protocol/packets/entities/SetEntitySeed.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/entities/SetEntitySeed.java`

## Types

### class `SetEntitySeed`

```java
public class SetEntitySeed implements Packet /* */
```

#### Fields

- `SetEntitySeed copy`
- `return copy`
- `int entitySeed`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SetEntitySeed obj`
- `return obj`
- `SetEntitySeed other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetEntitySeed clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetEntitySeed deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetEntitySeed)`
- **ctor** `return(this.entitySeed == other.entitySeed)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetEntitySeed()`
- **method** `public SetEntitySeed(int entitySeed)`
- **method** `public SetEntitySeed(@Nonnull SetEntitySeed other)`
- **method** `new SetEntitySeed()`
- **method** `new SetEntitySeed()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.entitySeed)`

