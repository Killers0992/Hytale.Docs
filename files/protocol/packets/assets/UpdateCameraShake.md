# protocol/packets/assets/UpdateCameraShake.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateCameraShake.java`

## Types

### class `UpdateCameraShake`

```java
public class UpdateCameraShake implements Packet
```

#### Fields

- `UpdateCameraShake copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int key`
- `CameraShake> m`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateCameraShake obj`
- `return obj`
- `UpdateCameraShake other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `CameraShake> profiles`
- `int profilesCount`
- `< profilesCount`
- `int profilesCount`
- `< profilesCount`
- `int profilesSize`
- `int size`
- `return size`
- `return true`
- `UpdateType type`  
  _public_
- `CameraShake val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateCameraShake clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateCameraShake deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("Profiles", profilesCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid dictionary count for Profiles")`
- **ctor** `error("Profiles exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < profilesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < profilesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(pos)`
- **ctor** `hash(new Object[] { this.type, this.profiles })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.profiles != null)`
- **ctor** `if(this.profiles != null)`
- **ctor** `if(profilesCount < 0)`
- **ctor** `if(profilesCount > 4096000)`
- **ctor** `if(this.profiles != null)`
- **ctor** `if(obj instanceof UpdateCameraShake)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Profiles", profilesCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(profilesCount)`
- **method** `public UpdateCameraShake(@Nonnull UpdateType type, @Nullable Map<Integer, CameraShake> profiles)`
- **method** `public UpdateCameraShake(@Nonnull UpdateCameraShake other)`
- **method** `new UpdateCameraShake()`
- **method** `new UpdateCameraShake()`
- **method** `public UpdateCameraShake()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`

