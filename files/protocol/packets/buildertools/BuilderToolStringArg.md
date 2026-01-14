# protocol/packets/buildertools/BuilderToolStringArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolStringArg.java`

## Types

### class `BuilderToolStringArg`

```java
public class BuilderToolStringArg
```

#### Fields

- `BuilderToolStringArg copy`
- `return copy`
- `int defaultLen`
- `String defaultValue`  
  _public_
- `int defaultValueLen`
- `int defaultValueVarLen`
- `return false`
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
- `BuilderToolStringArg obj`
- `return obj`
- `BuilderToolStringArg other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `public BuilderToolStringArg()`
- **method** `public BuilderToolStringArg(@Nullable String defaultValue)`
- **method** `public BuilderToolStringArg(@Nonnull BuilderToolStringArg other)`
- **method** `new BuilderToolStringArg()`
- **method** `new BuilderToolStringArg()`
- **method** `BuilderToolStringArg clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolStringArg deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.defaultValue, other.defaultValue)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid string length for Default")`
- **ctor** `error("Default exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Default")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `hash(new Object[] { this.defaultValue })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(defaultLen < 0)`
- **ctor** `if(defaultLen > 4096000)`
- **ctor** `if(obj instanceof BuilderToolStringArg)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Default", defaultValueLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.defaultValue)`
- **ctor** `stringTooLong("Default", defaultValueLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.defaultValue, 4096000)`

