# protocol/packets/inventory/UpdatePlayerInventory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/inventory/UpdatePlayerInventory.java`

## Types

### class `UpdatePlayerInventory`

```java
public class UpdatePlayerInventory implements Packet /* */
```

#### Fields

- `InventorySection armor`  
  _public_
- `int armorOffset`
- `int armorOffsetSlot`
- `ValidationResult armorResult`
- `InventorySection backpack`  
  _public_
- `int backpackOffset`
- `int backpackOffsetSlot`
- `ValidationResult backpackResult`
- `InventorySection builderMaterial`  
  _public_
- `int builderMaterialOffset`
- `int builderMaterialOffsetSlot`
- `ValidationResult builderMaterialResult`
- `UpdatePlayerInventory copy`
- `return copy`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `int fieldOffset5`
- `int fieldOffset6`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `InventorySection hotbar`  
  _public_
- `int hotbarOffset`
- `int hotbarOffsetSlot`
- `ValidationResult hotbarResult`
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
- `UpdatePlayerInventory obj`
- `return obj`
- `UpdatePlayerInventory other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos`
- `int pos0`
- `int pos1`
- `int pos2`
- `int pos3`
- `int pos4`
- `int pos5`
- `int pos6`
- `int size`
- `return size`
- `SortType sortType`  
  _public_
- `int startPos`
- `InventorySection storage`  
  _public_
- `int storageOffset`
- `int storageOffsetSlot`
- `ValidationResult storageResult`
- `InventorySection tools`  
  _public_
- `int toolsOffset`
- `int toolsOffsetSlot`
- `ValidationResult toolsResult`
- `return true`
- `InventorySection utility`  
  _public_
- `int utilityOffset`
- `int utilityOffsetSlot`
- `ValidationResult utilityResult`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `int varPos4`
- `int varPos5`
- `int varPos6`

#### Methods / Constructors

- **method** `UpdatePlayerInventory clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos0)`
- **ctor** `computeBytesConsumed(buf, pos1)`
- **ctor** `computeBytesConsumed(buf, pos2)`
- **ctor** `computeBytesConsumed(buf, pos3)`
- **ctor** `computeBytesConsumed(buf, pos4)`
- **ctor** `computeBytesConsumed(buf, pos5)`
- **ctor** `computeBytesConsumed(buf, pos6)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **ctor** `computeSize()`
- **method** `UpdatePlayerInventory deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, varPos0)`
- **ctor** `deserialize(buf, varPos1)`
- **ctor** `deserialize(buf, varPos2)`
- **ctor** `deserialize(buf, varPos3)`
- **ctor** `deserialize(buf, varPos4)`
- **ctor** `deserialize(buf, varPos5)`
- **ctor** `deserialize(buf, varPos6)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 30 bytes")`
- **ctor** `error("Invalid offset for Storage")`
- **ctor** `error("Offset out of bounds for Storage")`
- **ctor** `error("Invalid offset for Armor")`
- **ctor** `error("Offset out of bounds for Armor")`
- **ctor** `error("Invalid offset for Hotbar")`
- **ctor** `error("Offset out of bounds for Hotbar")`
- **ctor** `error("Invalid offset for Utility")`
- **ctor** `error("Offset out of bounds for Utility")`
- **ctor** `error("Invalid offset for BuilderMaterial")`
- **ctor** `error("Offset out of bounds for BuilderMaterial")`
- **ctor** `error("Invalid offset for Tools")`
- **ctor** `error("Offset out of bounds for Tools")`
- **ctor** `error("Invalid offset for Backpack")`
- **ctor** `error("Offset out of bounds for Backpack")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(offset + 6)`
- **ctor** `getIntLE(offset + 10)`
- **ctor** `getIntLE(offset + 14)`
- **ctor** `getIntLE(offset + 18)`
- **ctor** `getIntLE(offset + 22)`
- **ctor** `getIntLE(offset + 26)`
- **ctor** `hash(new Object[] { this.storage, this.armor, this.hotbar, this.utility, this.builderMaterial, this.tools, this.backpack, this.sortType })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.storage != null)`
- **ctor** `if(this.armor != null)`
- **ctor** `if(this.hotbar != null)`
- **ctor** `if(this.utility != null)`
- **ctor** `if(this.builderMaterial != null)`
- **ctor** `if(this.tools != null)`
- **ctor** `if(this.backpack != null)`
- **ctor** `if(storageOffset < 0)`
- **ctor** `if(armorOffset < 0)`
- **ctor** `if(hotbarOffset < 0)`
- **ctor** `if(utilityOffset < 0)`
- **ctor** `if(builderMaterialOffset < 0)`
- **ctor** `if(toolsOffset < 0)`
- **ctor** `if(backpackOffset < 0)`
- **ctor** `if(obj instanceof UpdatePlayerInventory)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(storageOffsetSlot, -1)`
- **ctor** `setIntLE(armorOffsetSlot, -1)`
- **ctor** `setIntLE(hotbarOffsetSlot, -1)`
- **ctor** `setIntLE(utilityOffsetSlot, -1)`
- **ctor** `setIntLE(builderMaterialOffsetSlot, -1)`
- **ctor** `setIntLE(toolsOffsetSlot, -1)`
- **ctor** `setIntLE(backpackOffsetSlot, -1)`
- **method** `public UpdatePlayerInventory(@Nullable InventorySection storage, @Nullable InventorySection armor, @Nullable InventorySection hotbar, @Nullable InventorySection utility, @Nullable InventorySection builderMaterial, @Nullable InventorySection tools, @Nullable InventorySection backpack, @Nonnull SortType sortType)`
- **method** `public UpdatePlayerInventory(@Nonnull UpdatePlayerInventory other)`
- **method** `new UpdatePlayerInventory()`
- **method** `new UpdatePlayerInventory()`
- **method** `public UpdatePlayerInventory()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`

