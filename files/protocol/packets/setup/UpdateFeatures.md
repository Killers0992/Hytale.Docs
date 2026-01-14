# protocol/packets/setup/UpdateFeatures.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/setup/UpdateFeatures.java`

## Types

### class `UpdateFeatures`

```java
public class UpdateFeatures implements Packet
```

#### Fields

- `UpdateFeatures copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `Boolean> features`
- `int featuresCount`
- `< featuresCount`
- `int featuresCount`
- `< featuresCount`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `ClientFeature key`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateFeatures obj`
- `return obj`
- `UpdateFeatures other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `boolean val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateFeatures clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateFeatures deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `dictionaryTooLarge("Features", featuresCount, 4096000)`
- **ctor** `duplicateKey("features", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.features, other.features)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid dictionary count for Features")`
- **ctor** `error("Features exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `for(int i = 0; i < featuresCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < featuresCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.features })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.features != null)`
- **ctor** `if(featuresCount < 0)`
- **ctor** `if(featuresCount > 4096000)`
- **ctor** `if(obj instanceof UpdateFeatures)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Features", featuresCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(featuresCount)`
- **method** `public UpdateFeatures()`
- **method** `public UpdateFeatures(@Nullable Map<ClientFeature, Boolean> features)`
- **method** `public UpdateFeatures(@Nonnull UpdateFeatures other)`
- **method** `new UpdateFeatures()`
- **method** `new UpdateFeatures()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`

