# server/core/prefab/selection/mask/BlockPattern.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/prefab/selection/mask/BlockPattern.java`

## Types

### class `BlockPattern`

```java
public class BlockPattern
```

### class `BlockEntry`

```java
final class BlockEntry extends Record
```

#### Fields

- `String blockTypeKey`  
  _final_
- `Codec<BlockEntry> CODEC`  
  _static_
- `int end`
- `int filler`  
  _final_
- `int filler`
- `int fillerX`
- `int fillerX`
- `int fillerY`
- `int fillerY`
- `int fillerZ`
- `int fillerZ`
- `int firstComma`
- `int i`
- `int i`
- `int i`
- `int i`
- `String name`
- `StringBuilder out`
- `RotationTuple rot`
- `int rotation`  
  _final_
- `Rotation rotationPitch`
- `Rotation rotationRoll`
- `Rotation rotationYaw`
- `int secondComma`
- `int start`
- `int start`
- `int start`
- `int start`

#### Methods / Constructors

- **ctor** `append(fillerZ)`
- **method** `public BlockEntry(String blockTypeKey, int rotation, int filler)`
- **method** `String blockTypeKey()`  
  _public_
- **method** `BlockEntry decode(String key)`  
  _static_
- **method** `String encode()`  
  _private_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int filler()`  
  _public_
- **ctor** `get(this.rotation)`
- **method** `int hashCode()`  
  _final_
- **ctor** `if(this.filler != 0)`
- **method** `new IllegalArgumentException("Invalid filler metadata! Missing comma")`
- **method** `new IllegalArgumentException("Invalid filler metadata! Missing second comma")`
- **ctor** `indexOf(',', start)`
- **ctor** `indexOf(',', firstComma + 1)`
- **ctor** `indexOf('|', start)`
- **ctor** `indexOf('|', start)`
- **ctor** `indexOf('|', start)`
- **ctor** `indexOf('|', start)`
- **ctor** `indexOf('|')`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `pack(fillerX, fillerY, fillerZ)`
- **ctor** `parseInt(key, start, firstComma, 10)`
- **ctor** `parseInt(key, firstComma + 1, secondComma, 10)`
- **ctor** `parseInt(key, secondComma + 1, i, 10)`
- **method** `int rotation()`  
  _public_
- **method** `new StringBuilder(this.blockTypeKey)`
- **ctor** `substring(0, end)`
- **method** `String toString()`  
  _final_
- **ctor** `toString()`
- **ctor** `unpackX(this.filler)`
- **ctor** `unpackY(this.filler)`
- **ctor** `unpackZ(this.filler)`

