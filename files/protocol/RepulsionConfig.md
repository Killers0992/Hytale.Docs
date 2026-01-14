# protocol/RepulsionConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/RepulsionConfig.java`

## Types

### class `RepulsionConfig`

```java
public class RepulsionConfig
```

#### Fields

- `RepulsionConfig copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `float maxForce`  
  _public_
- `float minForce`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `RepulsionConfig obj`
- `return obj`
- `RepulsionConfig other`
- `float radius`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `RepulsionConfig clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `RepulsionConfig deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 12 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof RepulsionConfig)`
- **method** `public RepulsionConfig()`
- **method** `public RepulsionConfig(float radius, float minForce, float maxForce)`
- **method** `public RepulsionConfig(@Nonnull RepulsionConfig other)`
- **method** `new RepulsionConfig()`
- **method** `new RepulsionConfig()`
- **ctor** `return(this.radius == other.radius && this.minForce == other.minForce && this.maxForce == other.maxForce)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.radius)`
- **ctor** `writeFloatLE(this.minForce)`
- **ctor** `writeFloatLE(this.maxForce)`

