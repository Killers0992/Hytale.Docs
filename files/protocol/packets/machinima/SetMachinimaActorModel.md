# protocol/packets/machinima/SetMachinimaActorModel.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/machinima/SetMachinimaActorModel.java`

## Types

### class `SetMachinimaActorModel`

```java
public class SetMachinimaActorModel implements Packet /* */
```

#### Fields

- `String actorName`  
  _public_
- `int actorNameLen`
- `int actorNameLen`
- `int actorNameOffset`
- `int actorNameOffsetSlot`
- `SetMachinimaActorModel copy`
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
- `Model model`  
  _public_
- `int modelOffset`
- `int modelOffsetSlot`
- `ValidationResult modelResult`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `SetMachinimaActorModel obj`
- `return obj`
- `SetMachinimaActorModel other`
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

- **method** `SetMachinimaActorModel clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `SetMachinimaActorModel deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `error("Invalid offset for Model")`
- **ctor** `error("Offset out of bounds for Model")`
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
- **ctor** `hash(new Object[] { this.model, this.sceneName, this.actorName })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.model != null)`
- **ctor** `if(this.sceneName != null)`
- **ctor** `if(this.actorName != null)`
- **ctor** `if(modelOffset < 0)`
- **ctor** `if(sceneNameOffset < 0)`
- **ctor** `if(sceneNameLen < 0)`
- **ctor** `if(sceneNameLen > 4096000)`
- **ctor** `if(actorNameOffset < 0)`
- **ctor** `if(actorNameLen < 0)`
- **ctor** `if(actorNameLen > 4096000)`
- **ctor** `if(obj instanceof SetMachinimaActorModel)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("SceneName", sceneNameLen)`
- **ctor** `negativeLength("ActorName", actorNameLen)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(modelOffsetSlot, -1)`
- **ctor** `setIntLE(sceneNameOffsetSlot, -1)`
- **ctor** `setIntLE(actorNameOffsetSlot, -1)`
- **method** `public SetMachinimaActorModel(@Nullable Model model, @Nullable String sceneName, @Nullable String actorName)`
- **method** `public SetMachinimaActorModel()`
- **method** `public SetMachinimaActorModel(@Nonnull SetMachinimaActorModel other)`
- **method** `new SetMachinimaActorModel()`
- **method** `new SetMachinimaActorModel()`
- **ctor** `stringSize(this.sceneName)`
- **ctor** `stringSize(this.actorName)`
- **ctor** `stringTooLong("SceneName", sceneNameLen, 4096000)`
- **ctor** `stringTooLong("ActorName", actorNameLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeVarString(buf, this.sceneName, 4096000)`
- **ctor** `writeVarString(buf, this.actorName, 4096000)`

