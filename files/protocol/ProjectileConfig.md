# protocol/ProjectileConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ProjectileConfig.java`

## Types

### class `ProjectileConfig`

```java
public class ProjectileConfig
```

#### Fields

- `ProjectileConfig copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `int dictPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `Integer> interactions`
- `int interactionsCount`
- `< interactionsCount`
- `int interactionsCount`
- `< interactionsCount`
- `int interactionsOffset`
- `int interactionsOffsetSlot`
- `InteractionType key`
- `double launchForce`  
  _public_
- `int launchLocalSoundEventIndex`  
  _public_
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
- `ProjectileConfig obj`
- `return obj`
- `ProjectileConfig other`
- `PhysicsConfig physicsConfig`  
  _public_
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int projectileSoundEventIndex`  
  _public_
- `Direction rotationOffset`  
  _public_
- `int size`
- `return size`
- `Vector3f spawnOffset`  
  _public_
- `int startPos`
- `return true`
- `int val`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`

#### Methods / Constructors

- **method** `ProjectileConfig clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `ProjectileConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, offset + 131)`
- **ctor** `deserialize(buf, offset + 143)`
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `dictionaryTooLarge("Interactions", interactionsCount, 4096000)`
- **ctor** `duplicateKey("interactions", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 171 bytes")`
- **ctor** `error("Invalid offset for Model")`
- **ctor** `error("Offset out of bounds for Model")`
- **ctor** `error("Invalid offset for Interactions")`
- **ctor** `error("Offset out of bounds for Interactions")`
- **ctor** `error("Invalid dictionary count for Interactions")`
- **ctor** `error("Interactions exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `for(int i = 0; i < interactionsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < interactionsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getDoubleLE(offset + 123)`
- **ctor** `getIntLE(offset + 155)`
- **ctor** `getIntLE(offset + 159)`
- **ctor** `getIntLE(offset + 163)`
- **ctor** `getIntLE(offset + 167)`
- **ctor** `getIntLE(dictPos)`
- **ctor** `getIntLE(offset + 163)`
- **ctor** `getIntLE(offset + 167)`
- **ctor** `getIntLE(offset + 163)`
- **ctor** `getIntLE(offset + 167)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.physicsConfig != null)`
- **ctor** `if(this.spawnOffset != null)`
- **ctor** `if(this.rotationOffset != null)`
- **ctor** `if(this.model != null)`
- **ctor** `if(modelOffset < 0)`
- **ctor** `if(interactionsOffset < 0)`
- **ctor** `if(interactionsCount < 0)`
- **ctor** `if(interactionsCount > 4096000)`
- **ctor** `if(obj instanceof ProjectileConfig)`
- **ctor** `length(buf, varPos1)`
- **ctor** `length(buf, pos1)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Interactions", interactionsCount)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buffer, pos)`
- **method** `public ProjectileConfig(@Nullable PhysicsConfig physicsConfig, @Nullable Model model, double launchForce, @Nullable Vector3f spawnOffset, @Nullable Direction rotationOffset, @Nullable Map<InteractionType, Integer> interactions, int launchLocalSoundEventIndex, int projectileSoundEventIndex)`
- **method** `public ProjectileConfig()`
- **method** `public ProjectileConfig(@Nonnull ProjectileConfig other)`
- **method** `new ProjectileConfig()`
- **method** `new ProjectileConfig()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(modelOffsetSlot, -1)`
- **ctor** `setIntLE(interactionsOffsetSlot, -1)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeDoubleLE(this.launchForce)`
- **ctor** `writeIntLE(this.launchLocalSoundEventIndex)`
- **ctor** `writeIntLE(this.projectileSoundEventIndex)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writeZero(122)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(12)`

