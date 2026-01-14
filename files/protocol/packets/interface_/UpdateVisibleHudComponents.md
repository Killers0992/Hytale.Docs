# protocol/packets/interface_/UpdateVisibleHudComponents.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/UpdateVisibleHudComponents.java`

## Types

### class `UpdateVisibleHudComponents`

```java
public class UpdateVisibleHudComponents implements Packet
```

#### Fields

- `int arrLen`
- `UpdateVisibleHudComponents copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateVisibleHudComponents obj`
- `return obj`
- `UpdateVisibleHudComponents other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `HudComponent[] visibleComponents`  
  _public_
- `int visibleComponentsCount`
- `< visibleComponentsCount`
- `int visibleComponentsCount`
- `int visibleComponentsVarLen`

#### Methods / Constructors

- **ctor** `arrayTooLong("VisibleComponents", visibleComponentsCount, 4096000)`
- **ctor** `arrayTooLong("VisibleComponents", this.visibleComponents.length, 4096000)`
- **method** `UpdateVisibleHudComponents clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateVisibleHudComponents deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid array count for VisibleComponents")`
- **ctor** `error("VisibleComponents exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading VisibleComponents")`
- **ctor** `for(int i = 0; i < visibleComponentsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.visibleComponents != null)`
- **ctor** `if(visibleComponentsCount < 0)`
- **ctor** `if(visibleComponentsCount > 4096000)`
- **ctor** `if(obj instanceof UpdateVisibleHudComponents)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("VisibleComponents", visibleComponentsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(visibleComponentsCount)`
- **method** `public UpdateVisibleHudComponents()`
- **method** `public UpdateVisibleHudComponents(@Nullable HudComponent[] visibleComponents)`
- **method** `public UpdateVisibleHudComponents(@Nonnull UpdateVisibleHudComponents other)`
- **method** `new UpdateVisibleHudComponents()`
- **method** `new UpdateVisibleHudComponents()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.visibleComponents.length)`
- **ctor** `writeByte(nullBits)`

