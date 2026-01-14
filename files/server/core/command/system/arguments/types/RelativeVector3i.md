# server/core/command/system/arguments/types/RelativeVector3i.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/RelativeVector3i.java`

## Types

### class `RelativeVector3i`

```java
public class RelativeVector3i
```

#### Fields

- `BuilderCodec<RelativeVector3i> CODEC`  
  _final_
- `RelativeInteger x`  
  _private_
- `RelativeInteger y`  
  _private_
- `RelativeInteger z`  
  _private_
- `RelativeVector3i ZERO`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `isRelative()`
- **ctor** `isRelative()`
- **ctor** `isRelative()`
- **method** `boolean isRelativeX()`  
  _public_
- **method** `boolean isRelativeY()`  
  _public_
- **method** `boolean isRelativeZ()`  
  _public_
- **method** `public RelativeVector3i(RelativeInteger x, RelativeInteger y, RelativeInteger z)`
- **method** `protected RelativeVector3i()`
- **method** `Vector3i resolve(int xBase, int yBase, int zBase)`  
  _public_
- **method** `Vector3i resolve(@Nonnull Vector3i base)`  
  _public_
- **method** `return resolve(base.x, base.y, base.z)`
- **method** `String toString()`  
  _public_

