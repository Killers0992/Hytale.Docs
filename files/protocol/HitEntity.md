# protocol/HitEntity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/HitEntity.java`

## Types

### class `HitEntity`

```java
public class HitEntity
```

#### Fields

- `int arrLen`
- `< arrLen`
- `HitEntity copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `EntityMatcher[] matchers`  
  _public_
- `int matchersCount`
- `< matchersCount`
- `int matchersCount`
- `int matchersVarLen`
- `int MAX_SIZE`  
  _final_
- `int next`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `HitEntity obj`
- `return obj`
- `HitEntity other`
- `int pos`
- `int pos`
- `int pos`
- `int result`
- `return result`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("Matchers", matchersCount, 4096000)`
- **ctor** `arrayTooLong("Matchers", this.matchers.length, 4096000)`
- **method** `HitEntity clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeSize()`  
  _public_
- **method** `HitEntity deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 5 bytes")`
- **ctor** `error("Invalid array count for Matchers")`
- **ctor** `error("Matchers exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading Matchers")`
- **ctor** `for(int i = 0; i < matchersCount; i++)`
- **ctor** `for(int i = 0; i < arrLen;)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode(this.next)`
- **method** `public HitEntity()`
- **method** `public HitEntity(int next, @Nullable EntityMatcher[] matchers)`
- **method** `public HitEntity(@Nonnull HitEntity other)`
- **method** `new HitEntity()`
- **method** `new HitEntity()`
- **ctor** `if(this.matchers != null)`
- **ctor** `if(matchersCount < 0)`
- **ctor** `if(matchersCount > 4096000)`
- **ctor** `if(obj instanceof HitEntity)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("Matchers", matchersCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(matchersCount)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `write(buf, this.matchers.length)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.next)`

