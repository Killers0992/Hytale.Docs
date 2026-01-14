# server/core/command/system/arguments/types/Coord.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/Coord.java`

## Types

### class `Coord`

```java
public class Coord
```

#### Fields

- `boolean chunk`  
  _final_
- `boolean chunk`
- `boolean height`  
  _final_
- `boolean height`
- `int index`
- `boolean relative`  
  _final_
- `boolean relative`
- `String rest`
- `String str1`
- `double val`
- `double value`  
  _final_
- `WorldChunk worldCoords`

#### Methods / Constructors

- **method** `public Coord(double value, boolean height, boolean relative, boolean chunk)`
- **method** `new Coord(0.0D, true, relative, chunk)`
- **method** `new Coord(0.0D, height, true, chunk)`
- **method** `new Coord(0.0D, height, relative, true)`
- **method** `double getValue()`  
  _public_
- **ctor** `if(this.height)`
- **method** `boolean isChunk()`  
  _public_
- **method** `boolean isHeight()`  
  _public_
- **method** `boolean isNotBase()`  
  _public_
- **method** `boolean isRelative()`  
  _public_
- **method** `Coord parse(@Nonnull String str)`  
  _static_
- **method** `return resolve(base)`
- **ctor** `resolve(0.0D)`
- **method** `return resolve(base)`
- **method** `double resolve(double base)`  
  _protected_
- **method** `double resolveXZ(double base)`  
  _public_
- **method** `double resolveYAtWorldCoords(double base, @Nonnull World world, double x, double z)`  
  _public_
- **ctor** `return(!this.height && !this.relative && !this.chunk)`
- **ctor** `substring(index)`
- **ctor** `substring(index)`

