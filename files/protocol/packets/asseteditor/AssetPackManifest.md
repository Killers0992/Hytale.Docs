# protocol/packets/asseteditor/AssetPackManifest.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/asseteditor/AssetPackManifest.java`

## Types

### class `AssetPackManifest`

```java
public class AssetPackManifest
```

#### Fields

- `int arrLen`
- `< arrLen`
- `AuthorInfo[] authors`  
  _public_
- `int authorsCount`
- `< authorsCount`
- `int authorsCount`
- `< authorsCount`
- `int authorsOffset`
- `int authorsOffsetSlot`
- `int authorsSize`
- `AssetPackManifest copy`
- `return copy`
- `String description`  
  _public_
- `int descriptionLen`
- `int descriptionLen`
- `int descriptionOffset`
- `int descriptionOffsetSlot`
- `int elemPos`
- `return false`
- `int fieldOffset0`
- `int fieldOffset1`
- `int fieldOffset2`
- `int fieldOffset3`
- `int fieldOffset4`
- `int fieldOffset5`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `String group`  
  _public_
- `int groupLen`
- `int groupLen`
- `int groupOffset`
- `int groupOffsetSlot`
- `int i`
- `int i`
- `int i`
- `int MAX_SIZE`  
  _final_
- `int maxEnd`
- `return maxEnd`
- `String name`  
  _public_
- `int nameLen`
- `int nameLen`
- `int nameOffset`
- `int nameOffsetSlot`
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `AssetPackManifest obj`
- `return obj`
- `AssetPackManifest other`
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
- `int result`
- `return result`
- `int size`
- `return size`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `int sl`
- `int startPos`
- `ValidationResult structResult`
- `return true`
- `int varBlockStart`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int varIntLen`
- `int varPos0`
- `int varPos1`
- `int varPos2`
- `int varPos3`
- `int varPos4`
- `int varPos5`
- `String version`  
  _public_
- `int versionLen`
- `int versionLen`
- `int versionOffset`
- `int versionOffsetSlot`
- `String website`  
  _public_
- `int websiteLen`
- `int websiteLen`
- `int websiteOffset`
- `int websiteOffsetSlot`

#### Methods / Constructors

- **ctor** `arrayTooLong("Authors", authorsCount, 4096000)`
- **ctor** `arrayTooLong("Authors", this.authors.length, 4096000)`
- **method** `public AssetPackManifest(@Nullable String name, @Nullable String group, @Nullable String website, @Nullable String description, @Nullable String version, @Nullable AuthorInfo[] authors)`
- **method** `public AssetPackManifest()`
- **method** `public AssetPackManifest(@Nonnull AssetPackManifest other)`
- **method** `new AssetPackManifest()`
- **method** `new AssetPackManifest()`
- **method** `AssetPackManifest clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, elemPos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos5)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `AssetPackManifest deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, elemPos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 25 bytes")`
- **ctor** `error("Invalid offset for Name")`
- **ctor** `error("Offset out of bounds for Name")`
- **ctor** `error("Invalid string length for Name")`
- **ctor** `error("Name exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Name")`
- **ctor** `error("Invalid offset for Group")`
- **ctor** `error("Offset out of bounds for Group")`
- **ctor** `error("Invalid string length for Group")`
- **ctor** `error("Group exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Group")`
- **ctor** `error("Invalid offset for Website")`
- **ctor** `error("Offset out of bounds for Website")`
- **ctor** `error("Invalid string length for Website")`
- **ctor** `error("Website exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Website")`
- **ctor** `error("Invalid offset for Description")`
- **ctor** `error("Offset out of bounds for Description")`
- **ctor** `error("Invalid string length for Description")`
- **ctor** `error("Description exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Description")`
- **ctor** `error("Invalid offset for Version")`
- **ctor** `error("Offset out of bounds for Version")`
- **ctor** `error("Invalid string length for Version")`
- **ctor** `error("Version exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Version")`
- **ctor** `error("Invalid offset for Authors")`
- **ctor** `error("Offset out of bounds for Authors")`
- **ctor** `error("Invalid array count for Authors")`
- **ctor** `error("Authors exceeds max length 4096000")`
- **ctor** `for(int i = 0; i < authorsCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `for(int i = 0; i < authorsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **ctor** `getIntLE(offset + 21)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.name)`
- **ctor** `hashCode(this.group)`
- **ctor** `hashCode(this.website)`
- **ctor** `hashCode(this.description)`
- **ctor** `hashCode(this.version)`
- **ctor** `if(this.name != null)`
- **ctor** `if(this.group != null)`
- **ctor** `if(this.website != null)`
- **ctor** `if(this.description != null)`
- **ctor** `if(this.version != null)`
- **ctor** `if(this.authors != null)`
- **ctor** `if(this.authors != null)`
- **ctor** `if(nameOffset < 0)`
- **ctor** `if(nameLen < 0)`
- **ctor** `if(nameLen > 4096000)`
- **ctor** `if(groupOffset < 0)`
- **ctor** `if(groupLen < 0)`
- **ctor** `if(groupLen > 4096000)`
- **ctor** `if(websiteOffset < 0)`
- **ctor** `if(websiteLen < 0)`
- **ctor** `if(websiteLen > 4096000)`
- **ctor** `if(descriptionOffset < 0)`
- **ctor** `if(descriptionLen < 0)`
- **ctor** `if(descriptionLen > 4096000)`
- **ctor** `if(versionOffset < 0)`
- **ctor** `if(versionLen < 0)`
- **ctor** `if(versionLen > 4096000)`
- **ctor** `if(authorsOffset < 0)`
- **ctor** `if(authorsCount < 0)`
- **ctor** `if(authorsCount > 4096000)`
- **ctor** `if(obj instanceof AssetPackManifest)`
- **ctor** `length(buf, varPos5)`
- **ctor** `length(buf, pos5)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Name", nameLen)`
- **ctor** `negativeLength("Group", groupLen)`
- **ctor** `negativeLength("Website", websiteLen)`
- **ctor** `negativeLength("Description", descriptionLen)`
- **ctor** `negativeLength("Version", versionLen)`
- **ctor** `negativeLength("Authors", authorsCount)`
- **ctor** `peek(buf, varPos0)`
- **ctor** `peek(buf, varPos1)`
- **ctor** `peek(buf, varPos2)`
- **ctor** `peek(buf, varPos3)`
- **ctor** `peek(buf, varPos4)`
- **ctor** `peek(buf, varPos5)`
- **ctor** `peek(buf, pos0)`
- **ctor** `peek(buf, pos1)`
- **ctor** `peek(buf, pos2)`
- **ctor** `peek(buf, pos3)`
- **ctor** `peek(buf, pos4)`
- **ctor** `peek(buf, pos5)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, varPos0, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos1, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos2, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos3, PacketIO.UTF8)`
- **ctor** `readVarString(buf, varPos4, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `setIntLE(nameOffsetSlot, -1)`
- **ctor** `setIntLE(groupOffsetSlot, -1)`
- **ctor** `setIntLE(websiteOffsetSlot, -1)`
- **ctor** `setIntLE(descriptionOffsetSlot, -1)`
- **ctor** `setIntLE(versionOffsetSlot, -1)`
- **ctor** `setIntLE(authorsOffsetSlot, -1)`
- **ctor** `stringSize(this.name)`
- **ctor** `stringSize(this.group)`
- **ctor** `stringSize(this.website)`
- **ctor** `stringSize(this.description)`
- **ctor** `stringSize(this.version)`
- **ctor** `stringTooLong("Name", nameLen, 4096000)`
- **ctor** `stringTooLong("Group", groupLen, 4096000)`
- **ctor** `stringTooLong("Website", websiteLen, 4096000)`
- **ctor** `stringTooLong("Description", descriptionLen, 4096000)`
- **ctor** `stringTooLong("Version", versionLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `write(buf, this.authors.length)`
- **ctor** `writeByte(nullBits)`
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
- **ctor** `writeVarString(buf, this.name, 4096000)`
- **ctor** `writeVarString(buf, this.group, 4096000)`
- **ctor** `writeVarString(buf, this.website, 4096000)`
- **ctor** `writeVarString(buf, this.description, 4096000)`
- **ctor** `writeVarString(buf, this.version, 4096000)`

