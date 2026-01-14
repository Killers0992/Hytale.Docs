# server/core/modules/blockhealth/FragileBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/blockhealth/FragileBlock.java`

## Types

### class `FragileBlock`

```java
public class FragileBlock implements Cloneable
```

#### Fields

- `float durationSeconds`  
  _private_

#### Methods / Constructors

- **method** `FragileBlock clone()`  
  _protected_
- **method** `void deserialize(@Nonnull ByteBuf buf, byte version)`  
  _public_
- **method** `public FragileBlock(float durationSeconds)`
- **method** `public FragileBlock()`
- **method** `new FragileBlock(this.durationSeconds)`
- **method** `float getDurationSeconds()`  
  _public_
- **ctor** `readFloat()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `void setDurationSeconds(float durationSeconds)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `writeFloat(this.durationSeconds)`

