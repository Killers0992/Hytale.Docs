# protocol/packets/buildertools/BuilderToolBlockArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/buildertools/BuilderToolBlockArg.java`

## Types

### class `BuilderToolBlockArg`

```java
public class BuilderToolBlockArg
```

#### Fields

- `boolean allowPattern`  
  _public_
- `BuilderToolBlockArg copy`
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
- `BuilderToolBlockArg obj`
- `return obj`
- `BuilderToolBlockArg other`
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

- **method** `public BuilderToolBlockArg()`
- **method** `public BuilderToolBlockArg(@Nullable String defaultValue, boolean allowPattern)`
- **method** `public BuilderToolBlockArg(@Nonnull BuilderToolBlockArg other)`
- **method** `new BuilderToolBlockArg()`
- **method** `new BuilderToolBlockArg()`
- **method** `BuilderToolBlockArg clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BuilderToolBlockArg deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid string length for Default")`
- **ctor** `error("Default exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Default")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(defaultLen < 0)`
- **ctor** `if(defaultLen > 4096000)`
- **ctor** `if(obj instanceof BuilderToolBlockArg)`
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
- **ctor** `writeByte(this.allowPattern ? 1 : 0)`
- **ctor** `writeVarString(buf, this.defaultValue, 4096000)`

