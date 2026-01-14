# protocol/packets/world/UpdatePostFxSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/UpdatePostFxSettings.java`

## Types

### class `UpdatePostFxSettings`

```java
public class UpdatePostFxSettings implements Packet
```

#### Fields

- `UpdatePostFxSettings copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `float globalIntensity`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `UpdatePostFxSettings obj`
- `return obj`
- `UpdatePostFxSettings other`
- `int PACKET_ID`  
  _final_
- `float power`  
  _public_
- `float sunIntensity`  
  _public_
- `float sunshaftIntensity`  
  _public_
- `float sunshaftScale`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdatePostFxSettings clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdatePostFxSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 20 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **ctor** `getFloatLE(offset + 12)`
- **ctor** `getFloatLE(offset + 16)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof UpdatePostFxSettings)`
- **ctor** `return(this.globalIntensity == other.globalIntensity && this.power == other.power && this.sunshaftScale == other.sunshaftScale && this.sunIntensity == other.sunIntensity && this.sunshaftIntensity == other.sunshaftIntensity)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public UpdatePostFxSettings()`
- **method** `public UpdatePostFxSettings(float globalIntensity, float power, float sunshaftScale, float sunIntensity, float sunshaftIntensity)`
- **method** `public UpdatePostFxSettings(@Nonnull UpdatePostFxSettings other)`
- **method** `new UpdatePostFxSettings()`
- **method** `new UpdatePostFxSettings()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.globalIntensity)`
- **ctor** `writeFloatLE(this.power)`
- **ctor** `writeFloatLE(this.sunshaftScale)`
- **ctor** `writeFloatLE(this.sunIntensity)`
- **ctor** `writeFloatLE(this.sunshaftIntensity)`

