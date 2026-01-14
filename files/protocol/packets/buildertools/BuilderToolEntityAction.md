# protocol/packets/buildertools/BuilderToolEntityAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolEntityAction.java`

## Types

### class `BuilderToolEntityAction`

```java
public class BuilderToolEntityAction implements Packet /* */
```

#### Fields

- `EntityToolAction action`  
  _public_
- `BuilderToolEntityAction copy`
- `return copy`
- `int entityId`  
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
- `BuilderToolEntityAction obj`
- `return obj`
- `BuilderToolEntityAction other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolEntityAction(int entityId, @Nonnull EntityToolAction action)`
- **method** `public BuilderToolEntityAction(@Nonnull BuilderToolEntityAction other)`
- **method** `new BuilderToolEntityAction()`
- **method** `new BuilderToolEntityAction()`
- **method** `public BuilderToolEntityAction()`
- **method** `BuilderToolEntityAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolEntityAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BuilderToolEntityAction)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeIntLE(this.entityId)`

