# protocol/packets/assets/UpdateTranslations.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateTranslations.java`

## Types

### class `UpdateTranslations`

```java
public class UpdateTranslations implements Packet
```

#### Fields

- `UpdateTranslations copy`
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
- `String key`
- `int keyLen`
- `int keyLen`
- `int keyVarLen`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateTranslations obj`
- `return obj`
- `UpdateTranslations other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `String> translations`
- `int translationsCount`
- `< translationsCount`
- `int translationsCount`
- `< translationsCount`
- `int translationsSize`
- `return true`
- `UpdateType type`  
  _public_
- `String val`
- `int valLen`
- `int valueLen`
- `int valVarLen`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateTranslations clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateTranslations deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `dictionaryTooLarge("Translations", translationsCount, 4096000)`
- **ctor** `duplicateKey("translations", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid dictionary count for Translations")`
- **ctor** `error("Translations exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Invalid string length for value")`
- **ctor** `error("value exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading value")`
- **ctor** `for(int i = 0; i < translationsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < translationsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.type, this.translations })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.translations != null)`
- **ctor** `if(this.translations != null)`
- **ctor** `if(translationsCount < 0)`
- **ctor** `if(translationsCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(valueLen < 0)`
- **ctor** `if(valueLen > 4096000)`
- **ctor** `if(obj instanceof UpdateTranslations)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Translations", translationsCount)`
- **ctor** `negativeLength("key", keyLen)`
- **ctor** `negativeLength("val", valLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos)`
- **ctor** `readVarString(buf, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `size(translationsCount)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **ctor** `stringTooLong("val", valLen, 4096000)`
- **method** `public UpdateTranslations(@Nonnull UpdateType type, @Nullable Map<String, String> translations)`
- **method** `public UpdateTranslations(@Nonnull UpdateTranslations other)`
- **method** `new UpdateTranslations()`
- **method** `new UpdateTranslations()`
- **method** `public UpdateTranslations()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`

