# protocol/StairConnectedBlockRuleSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/StairConnectedBlockRuleSet.java`

## Types

### class `StairConnectedBlockRuleSet`

```java
public class StairConnectedBlockRuleSet
```

#### Fields

- `StairConnectedBlockRuleSet copy`
- `return copy`
- `int cornerLeftBlockId`  
  _public_
- `int cornerRightBlockId`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int invertedCornerLeftBlockId`  
  _public_
- `int invertedCornerRightBlockId`  
  _public_
- `String materialName`  
  _public_
- `int materialNameLen`
- `int materialNameLen`
- `int materialNameVarLen`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `StairConnectedBlockRuleSet obj`
- `return obj`
- `StairConnectedBlockRuleSet other`
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `int straightBlockId`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `StairConnectedBlockRuleSet clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `StairConnectedBlockRuleSet deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 21 bytes")`
- **ctor** `error("Invalid string length for MaterialName")`
- **ctor** `error("MaterialName exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading MaterialName")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **ctor** `getIntLE(offset + 5)`
- **ctor** `getIntLE(offset + 9)`
- **ctor** `getIntLE(offset + 13)`
- **ctor** `getIntLE(offset + 17)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(materialNameLen < 0)`
- **ctor** `if(materialNameLen > 4096000)`
- **ctor** `if(obj instanceof StairConnectedBlockRuleSet)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("MaterialName", materialNameLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public StairConnectedBlockRuleSet()`
- **method** `public StairConnectedBlockRuleSet(int straightBlockId, int cornerLeftBlockId, int cornerRightBlockId, int invertedCornerLeftBlockId, int invertedCornerRightBlockId, @Nullable String materialName)`
- **method** `public StairConnectedBlockRuleSet(@Nonnull StairConnectedBlockRuleSet other)`
- **method** `new StairConnectedBlockRuleSet()`
- **method** `new StairConnectedBlockRuleSet()`
- **ctor** `stringSize(this.materialName)`
- **ctor** `stringTooLong("MaterialName", materialNameLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.straightBlockId)`
- **ctor** `writeIntLE(this.cornerLeftBlockId)`
- **ctor** `writeIntLE(this.cornerRightBlockId)`
- **ctor** `writeIntLE(this.invertedCornerLeftBlockId)`
- **ctor** `writeIntLE(this.invertedCornerRightBlockId)`
- **ctor** `writeVarString(buf, this.materialName, 4096000)`

