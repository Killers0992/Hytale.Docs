# protocol/EntityMatcher.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/EntityMatcher.java`

## Types

### class `EntityMatcher`

```java
public class EntityMatcher
```

#### Fields

- `EntityMatcher copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean invert`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `EntityMatcher obj`
- `return obj`
- `EntityMatcher other`
- `return true`
- `EntityMatcherType type`  
  _public_
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `EntityMatcher clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `EntityMatcher deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `public EntityMatcher(@Nonnull EntityMatcherType type, boolean invert)`
- **method** `public EntityMatcher(@Nonnull EntityMatcher other)`
- **method** `new EntityMatcher()`
- **method** `new EntityMatcher()`
- **method** `public EntityMatcher()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof EntityMatcher)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.invert ? 1 : 0)`

