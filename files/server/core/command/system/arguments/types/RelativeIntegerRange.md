# server/core/command/system/arguments/types/RelativeIntegerRange.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/RelativeIntegerRange.java`

## Types

### class `RelativeIntegerRange`

```java
public class RelativeIntegerRange
```

#### Fields

- `BuilderCodec<RelativeIntegerRange> CODEC`  
  _final_
- `RelativeInteger max`  
  _private_
- `RelativeInteger min`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `int getNumberInRange(int base)`  
  _public_
- **method** `new RelativeInteger(min, false)`
- **method** `new RelativeInteger(max, false)`
- **method** `public RelativeIntegerRange(@Nonnull RelativeInteger min, @Nonnull RelativeInteger max)`
- **method** `protected RelativeIntegerRange()`
- **method** `public RelativeIntegerRange(int min, int max)`
- **ctor** `resolve(base)`
- **method** `String toString()`  
  _public_

