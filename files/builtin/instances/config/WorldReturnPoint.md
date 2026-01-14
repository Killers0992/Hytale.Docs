# builtin/instances/config/WorldReturnPoint.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/config/WorldReturnPoint.java`

## Types

### class `WorldReturnPoint`

```java
public class WorldReturnPoint
```

#### Fields

- `BuilderCodec<WorldReturnPoint> CODEC`  
  _final_
- `boolean returnOnReconnect`  
  _private_
- `Transform returnPoint`  
  _private_
- `UUID world`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `WorldReturnPoint clone()`  
  _public_
- **method** `Transform getReturnPoint()`  
  _public_
- **method** `UUID getWorld()`  
  _public_
- **method** `boolean isReturnOnReconnect()`  
  _public_
- **method** `void setReturnOnReconnect(boolean returnOnReconnect)`  
  _public_
- **method** `void setReturnPoint(Transform returnPoint)`  
  _public_
- **method** `void setWorld(UUID world)`  
  _public_
- **method** `public WorldReturnPoint(UUID world, Transform returnPoint, boolean returnOnReconnect)`
- **method** `new WorldReturnPoint(this.world, this.returnPoint, this.returnOnReconnect)`
- **method** `public WorldReturnPoint()`

