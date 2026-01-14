# protocol/packets/machinima/UpdateMachinimaScene.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/machinima/UpdateMachinimaScene.java`

## Types

### class `UpdateMachinimaScene`

```java
public class UpdateMachinimaScene implements Packet /* */
```

#### Fields

- `int arrLen`
- `UpdateMachinimaScene copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float frame`  
  _public_
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateMachinimaScene obj`
- `return obj`
- `UpdateMachinimaScene other`
- `int PACKET_ID`  
  _final_
- `String player`  
  _public_
- `int playerLen`
- `int playerLen`
- `int playerOffset`
- `int playerOffsetSlot`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int result`
- `return result`
- `byte[] scene`  
  _public_
- `int sceneCount`
- `< sceneCount`
- `int sceneCount`
- `String sceneName`  
  _public_
- `int sceneNameLen`
- `int sceneNameLen`
- `int sceneNameOffset`
- `int sceneNameOffsetSlot`
- `int sceneOffset`
- `int sceneOffsetSlot`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int startPos`
- `return true`
- `SceneUpdateType updateType`  
  _public_
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`

#### Methods / Constructors

- **ctor** `arrayTooLong("Scene", sceneCount, 4096000)`
- **ctor** `arrayTooLong("Scene", this.scene.length, 4096000)`
- **method** `UpdateMachinimaScene clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateMachinimaScene deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 18 bytes")`
- **ctor** `error("Invalid offset for Player")`
- **ctor** `error("Offset out of bounds for Player")`
- **ctor** `error("Invalid string length for Player")`
- **ctor** `error("Player exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Player")`
- **ctor** `error("Invalid offset for SceneName")`
- **ctor** `error("Offset out of bounds for SceneName")`
- **ctor** `error("Invalid string length for SceneName")`
- **ctor** `error("SceneName exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading SceneName")`
- **ctor** `error("Invalid offset for Scene")`
- **ctor** `error("Offset out of bounds for Scene")`
- **ctor** `error("Invalid array count for Scene")`
- **ctor** `error("Scene exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Scene")`
- **ctor** `for(int i = 0; i < sceneCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(varPos2 + varIntLen + i * 1)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.player)`
- **ctor** `hashCode(this.sceneName)`
- **ctor** `hashCode(this.frame)`
- **ctor** `hashCode(this.updateType)`
- **ctor** `hashCode(this.scene)`
- **ctor** `if(this.player != null)`
- **ctor** `if(this.sceneName != null)`
- **ctor** `if(this.scene != null)`
- **ctor** `if(playerOffset < 0)`
- **ctor** `if(playerLen < 0)`
- **ctor** `if(playerLen > 4096000)`
- **ctor** `if(sceneNameOffset < 0)`
- **ctor** `if(sceneNameLen < 0)`
- **ctor** `if(sceneNameLen > 4096000)`
- **ctor** `if(sceneOffset < 0)`
- **ctor** `if(sceneCount < 0)`
- **ctor** `if(sceneCount > 4096000)`
- **ctor** `if(obj instanceof UpdateMachinimaScene)`
- **ctor** `length(buf, varPos2)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Player", playerLen)`
- **ctor** `negativeLength("SceneName", sceneNameLen)`
- **ctor** `negativeLength("Scene", sceneCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(playerOffsetSlot, -1)`
- **ctor** `setIntLE(sceneNameOffsetSlot, -1)`
- **ctor** `setIntLE(sceneOffsetSlot, -1)`
- **ctor** `stringSize(this.player)`
- **ctor** `stringSize(this.sceneName)`
- **ctor** `stringTooLong("Player", playerLen, 4096000)`
- **ctor** `stringTooLong("SceneName", sceneNameLen, 4096000)`
- **method** `public UpdateMachinimaScene(@Nullable String player, @Nullable String sceneName, float frame, @Nonnull SceneUpdateType updateType, @Nullable byte[] scene)`
- **method** `public UpdateMachinimaScene(@Nonnull UpdateMachinimaScene other)`
- **method** `new UpdateMachinimaScene()`
- **method** `new UpdateMachinimaScene()`
- **method** `public UpdateMachinimaScene()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.scene.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(item)`
- **ctor** `writeFloatLE(this.frame)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.player, 4096000)`
- **ctor** `writeVarString(buf, this.sceneName, 4096000)`

