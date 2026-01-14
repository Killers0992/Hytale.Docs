# protocol/InteractionSyncData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/InteractionSyncData.java`

## Types

### class `InteractionSyncData`

```java
public class InteractionSyncData
```

#### Fields

- `ApplyForceState applyForceState`  
  _public_
- `int arrLen`
- `< arrLen`
- `Position attackerPos`  
  _public_
- `Direction attackerRot`  
  _public_
- `BlockFace blockFace`  
  _public_
- `BlockPosition blockPosition`  
  _public_
- `BlockRotation blockRotation`  
  _public_
- `int chainingIndex`  
  _public_
- `float chargeValue`  
  _public_
- `InteractionSyncData copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `int elemPos`
- `int enteredRootInteraction`  
  _public_
- `int entityId`  
  _public_
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int flagIndex`  
  _public_
- `Integer> forkCounts`
- `int forkCountsCount`
- `< forkCountsCount`
- `int forkCountsCount`
- `< forkCountsCount`
- `int forkCountsOffset`
- `int forkCountsOffsetSlot`
- `UUID generatedUUID`  
  _public_
- `SelectedHitEntity[] hitEntities`  
  _public_
- `int hitEntitiesCount`
- `< hitEntitiesCount`
- `int hitEntitiesCount`
- `int hitEntitiesOffset`
- `int hitEntitiesOffsetSlot`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `InteractionType key`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `MovementDirection movementDirection`  
  _public_
- `int nextLabel`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `byte[] nullBits`
- `InteractionSyncData obj`
- `return obj`
- `int operationCounter`  
  _public_
- `InteractionSyncData other`
- `int placedBlockId`  
  _public_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `float progress`  
  _public_
- `float raycastDistance`  
  _public_
- `Position raycastHit`  
  _public_
- `Vector3f raycastNormal`  
  _public_
- `int result`
- `return result`
- `int rootInteraction`  
  _public_
- `int size`
- `return size`
- `int startPos`
- `InteractionState state`  
  _public_
- `int totalForks`  
  _public_
- `return true`
- `int val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **ctor** `arrayTooLong("HitEntities", hitEntitiesCount, 4096000)`
- **ctor** `arrayTooLong("HitEntities", this.hitEntities.length, 4096000)`
- **method** `InteractionSyncData clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos1)`
- **method** `int computeSize()`  
  _public_
- **method** `InteractionSyncData deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 27)`
- **ctor** `deserialize(buf, offset + 40)`
- **ctor** `deserialize(buf, offset + 59)`
- **ctor** `deserialize(buf, offset + 83)`
- **ctor** `deserialize(buf, offset + 95)`
- **ctor** `deserialize(buf, offset + 123)`
- **ctor** `deserialize(buf, elemPos)`
- **ctor** `dictionaryTooLarge("ForkCounts", forkCountsCount, 4096000)`
- **ctor** `duplicateKey("forkCounts", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 165 bytes")`
- **ctor** `error("Invalid offset for ForkCounts")`
- **ctor** `error("Offset out of bounds for ForkCounts")`
- **ctor** `error("Invalid dictionary count for ForkCounts")`
- **ctor** `error("ForkCounts exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `error("Invalid offset for HitEntities")`
- **ctor** `error("Offset out of bounds for HitEntities")`
- **ctor** `error("Invalid array count for HitEntities")`
- **ctor** `error("HitEntities exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading HitEntities")`
- **ctor** `for(int i = 0; i < forkCountsCount; i++)`
- **ctor** `for(int i = 0; i < hitEntitiesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < forkCountsCount; i++)`
- **ctor** `getFloatLE(offset + 3)`
- **ctor** `getFloatLE(offset + 47)`
- **ctor** `getFloatLE(offset + 119)`
- **ctor** `getIntLE(offset + 7)`
- **ctor** `getIntLE(offset + 11)`
- **ctor** `getIntLE(offset + 15)`
- **ctor** `getIntLE(offset + 19)`
- **ctor** `getIntLE(offset + 23)`
- **ctor** `getIntLE(offset + 43)`
- **ctor** `getIntLE(offset + 51)`
- **ctor** `getIntLE(offset + 55)`
- **ctor** `getIntLE(offset + 137)`
- **ctor** `getIntLE(offset + 157)`
- **ctor** `getIntLE(dictPos)`
- **ctor** `getIntLE(offset + 161)`
- **ctor** `getIntLE(offset + 157)`
- **ctor** `getIntLE(offset + 161)`
- **ctor** `getIntLE(offset + 157)`
- **ctor** `getIntLE(offset + 161)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.state)`
- **ctor** `hashCode(this.progress)`
- **ctor** `hashCode(this.operationCounter)`
- **ctor** `hashCode(this.rootInteraction)`
- **ctor** `hashCode(this.totalForks)`
- **ctor** `hashCode(this.entityId)`
- **ctor** `hashCode(this.enteredRootInteraction)`
- **ctor** `hashCode(this.blockPosition)`
- **ctor** `hashCode(this.blockFace)`
- **ctor** `hashCode(this.blockRotation)`
- **ctor** `hashCode(this.placedBlockId)`
- **ctor** `hashCode(this.chargeValue)`
- **ctor** `hashCode(this.forkCounts)`
- **ctor** `hashCode(this.chainingIndex)`
- **ctor** `hashCode(this.flagIndex)`
- **ctor** `hashCode(this.attackerPos)`
- **ctor** `hashCode(this.attackerRot)`
- **ctor** `hashCode(this.raycastHit)`
- **ctor** `hashCode(this.raycastDistance)`
- **ctor** `hashCode(this.raycastNormal)`
- **ctor** `hashCode(this.movementDirection)`
- **ctor** `hashCode(this.applyForceState)`
- **ctor** `hashCode(this.nextLabel)`
- **ctor** `hashCode(this.generatedUUID)`
- **ctor** `if(this.blockPosition != null)`
- **ctor** `if(this.blockRotation != null)`
- **ctor** `if(this.attackerPos != null)`
- **ctor** `if(this.attackerRot != null)`
- **ctor** `if(this.raycastHit != null)`
- **ctor** `if(this.raycastNormal != null)`
- **ctor** `if(this.generatedUUID != null)`
- **ctor** `if(this.hitEntities != null)`
- **ctor** `if(forkCountsOffset < 0)`
- **ctor** `if(forkCountsCount < 0)`
- **ctor** `if(forkCountsCount > 4096000)`
- **ctor** `if(hitEntitiesOffset < 0)`
- **ctor** `if(hitEntitiesCount < 0)`
- **ctor** `if(hitEntitiesCount > 4096000)`
- **ctor** `if(obj instanceof InteractionSyncData)`
- **method** `public InteractionSyncData(@Nonnull InteractionState state, float progress, int operationCounter, int rootInteraction, int totalForks, int entityId, int enteredRootInteraction, @Nullable BlockPosition blockPosition, @Nonnull BlockFace blockFace, @Nullable BlockRotation blockRotation, int placedBlockId, float chargeValue, @Nullable Map<InteractionType, Integer> forkCounts, int chainingIndex, int flagIndex, @Nullable SelectedHitEntity[] hitEntities, @Nullable Position attackerPos, @Nullable Direction attackerRot, @Nullable Position raycastHit, float raycastDistance, @Nullable Vector3f raycastNormal, @Nonnull MovementDirection movementDirection, @Nonnull ApplyForceState applyForceState, int nextLabel, @Nullable UUID generatedUUID)`
- **method** `public InteractionSyncData(@Nonnull InteractionSyncData other)`
- **method** `new InteractionSyncData()`
- **method** `new InteractionSyncData()`
- **method** `public InteractionSyncData()`
- **ctor** `length(buf, varPos0)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos0)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ForkCounts", forkCountsCount)`
- **ctor** `negativeLength("HitEntities", hitEntitiesCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readBytes(buf, offset, 2)`
- **ctor** `readBytes(buf, offset, 2)`
- **ctor** `readBytes(buffer, offset, 2)`
- **ctor** `readUUID(buf, offset + 141)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(forkCountsOffsetSlot, -1)`
- **ctor** `setIntLE(hitEntitiesOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.hitEntities.length)`
- **ctor** `writeBytes(nullBits)`
- **ctor** `writeFloatLE(this.progress)`
- **ctor** `writeFloatLE(this.chargeValue)`
- **ctor** `writeFloatLE(this.raycastDistance)`
- **ctor** `writeIntLE(this.operationCounter)`
- **ctor** `writeIntLE(this.rootInteraction)`
- **ctor** `writeIntLE(this.totalForks)`
- **ctor** `writeIntLE(this.entityId)`
- **ctor** `writeIntLE(this.enteredRootInteraction)`
- **ctor** `writeIntLE(this.placedBlockId)`
- **ctor** `writeIntLE(this.chainingIndex)`
- **ctor** `writeIntLE(this.flagIndex)`
- **ctor** `writeIntLE(this.nextLabel)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeUUID(buf, this.generatedUUID)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(3)`
- **ctor** `writeZero(24)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(24)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(16)`

