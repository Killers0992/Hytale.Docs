# protocol/packets/machinima/RequestMachinimaActorModel.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/machinima/RequestMachinimaActorModel.java`

## Types

### class `RequestMachinimaActorModel`

```java
public class RequestMachinimaActorModel implements Packet /* */
```

#### Fields

- `String actorName`  
  _public_
- `int actorNameLen`
- `int actorNameLen`
- `int actorNameOffset`
- `int actorNameOffsetSlot`
- `RequestMachinimaActorModel copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `String modelId`  
  _public_
- `int modelIdLen`
- `int modelIdLen`
- `int modelIdOffset`
- `int modelIdOffsetSlot`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `RequestMachinimaActorModel obj`
- `return obj`
- `RequestMachinimaActorModel other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `String sceneName`  
  _public_
- `int sceneNameLen`
- `int sceneNameLen`
- `int sceneNameOffset`
- `int sceneNameOffsetSlot`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int startPos`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `int varPos2`

#### Methods / Constructors

- **method** `RequestMachinimaActorModel clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `RequestMachinimaActorModel deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for ModelId")`
- **ctor** `error("Offset out of bounds for ModelId")`
- **ctor** `error("Invalid string length for ModelId")`
- **ctor** `error("ModelId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ModelId")`
- **ctor** `error("Invalid offset for SceneName")`
- **ctor** `error("Offset out of bounds for SceneName")`
- **ctor** `error("Invalid string length for SceneName")`
- **ctor** `error("SceneName exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading SceneName")`
- **ctor** `error("Invalid offset for ActorName")`
- **ctor** `error("Offset out of bounds for ActorName")`
- **ctor** `error("Invalid string length for ActorName")`
- **ctor** `error("ActorName exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ActorName")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `hash(new Object[] { this.modelId, this.sceneName, this.actorName })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.modelId != null)`
- **ctor** `if(this.sceneName != null)`
- **ctor** `if(this.actorName != null)`
- **ctor** `if(modelIdOffset < 0)`
- **ctor** `if(modelIdLen < 0)`
- **ctor** `if(modelIdLen > 4096000)`
- **ctor** `if(sceneNameOffset < 0)`
- **ctor** `if(sceneNameLen < 0)`
- **ctor** `if(sceneNameLen > 4096000)`
- **ctor** `if(actorNameOffset < 0)`
- **ctor** `if(actorNameLen < 0)`
- **ctor** `if(actorNameLen > 4096000)`
- **ctor** `if(obj instanceof RequestMachinimaActorModel)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ModelId", modelIdLen)`
- **ctor** `negativeLength("SceneName", sceneNameLen)`
- **ctor** `negativeLength("ActorName", actorNameLen)`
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
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `public RequestMachinimaActorModel()`
- **method** `public RequestMachinimaActorModel(@Nullable String modelId, @Nullable String sceneName, @Nullable String actorName)`
- **method** `public RequestMachinimaActorModel(@Nonnull RequestMachinimaActorModel other)`
- **method** `new RequestMachinimaActorModel()`
- **method** `new RequestMachinimaActorModel()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `setIntLE(modelIdOffsetSlot, -1)`
- **ctor** `setIntLE(sceneNameOffsetSlot, -1)`
- **ctor** `setIntLE(actorNameOffsetSlot, -1)`
- **ctor** `stringSize(this.modelId)`
- **ctor** `stringSize(this.sceneName)`
- **ctor** `stringSize(this.actorName)`
- **ctor** `stringTooLong("ModelId", modelIdLen, 4096000)`
- **ctor** `stringTooLong("SceneName", sceneNameLen, 4096000)`
- **ctor** `stringTooLong("ActorName", actorNameLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.modelId, 4096000)`
- **ctor** `writeVarString(buf, this.sceneName, 4096000)`
- **ctor** `writeVarString(buf, this.actorName, 4096000)`

