# procedurallib/logic/ResultBuffer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/ResultBuffer.java`

## Types

### class `ResultBuffer`

```java
public class ResultBuffer
```

#### Fields

- `Bounds2d bounds2d`  
  _final_
- `ResultBuffer2d buffer2d`  
  _final_
- `ResultBuffer3d buffer3d`  
  _final_
- `double distance`  
  _public_
- `double distance`  
  _public_
- `double distance2`  
  _public_
- `double distance2`  
  _public_
- `int hash`  
  _public_
- `int hash`  
  _public_
- `int hash2`  
  _public_
- `int hash2`  
  _public_
- `int ix`  
  _public_
- `int ix`  
  _public_
- `int ix2`  
  _public_
- `int ix2`  
  _public_
- `int iy`  
  _public_
- `int iy`  
  _public_
- `int iy2`  
  _public_
- `int iy2`  
  _public_
- `int iz`  
  _public_
- `int iz2`  
  _public_
- `double maxX`  
  _public_
- `double maxY`  
  _public_
- `double minX`  
  _public_
- `double minY`  
  _public_
- `double x`  
  _public_
- `double x`  
  _public_
- `double x2`  
  _public_
- `double x2`  
  _public_
- `double y`  
  _public_
- `double y`  
  _public_
- `double y2`  
  _public_
- `double y2`  
  _public_
- `double z`  
  _public_
- `double z2`  
  _public_

#### Methods / Constructors

- **method** `void assign(double minX, double minY, double maxX, double maxY)`  
  _public_
- **method** `new Bounds2d()`
- **method** `boolean contains(double x, double y)`  
  _public_
- **ctor** `if(distance < this.distance)`
- **ctor** `if(distance < this.distance)`
- **method** `else if(distance < this.distance2)`
- **ctor** `if(distance < this.distance)`
- **ctor** `if(distance < this.distance)`
- **method** `else if(distance < this.distance2)`
- **method** `void register(int hash, int ix, int iy, double distance, double x, double y)`  
  _public_
- **method** `void register(int hash, int ix, int iy, int iz, double distance, double x, double y, double z)`  
  _public_
- **method** `void register2(int hash, int ix, int iy, double distance, double x, double y)`  
  _public_
- **method** `void register2(int hash, int ix, int iy, int iz, double distance, double x, double y, double z)`  
  _public_
- **method** `new ResultBuffer2d()`
- **method** `new ResultBuffer3d()`
- **ctor** `return(x >= this.minX && x <= this.maxX && y >= this.minY && y <= this.maxY)`

### class `ResultBuffer2d`

```java
static class ResultBuffer2d
```

#### Fields

- `double distance`  
  _public_
- `double distance2`  
  _public_
- `int hash`  
  _public_
- `int hash2`  
  _public_
- `int ix`  
  _public_
- `int ix2`  
  _public_
- `int iy`  
  _public_
- `int iy2`  
  _public_
- `double x`  
  _public_
- `double x2`  
  _public_
- `double y`  
  _public_
- `double y2`  
  _public_

#### Methods / Constructors

- **ctor** `if(distance < this.distance)`
- **ctor** `if(distance < this.distance)`
- **method** `else if(distance < this.distance2)`
- **method** `void register(int hash, int ix, int iy, double distance, double x, double y)`  
  _public_
- **method** `void register2(int hash, int ix, int iy, double distance, double x, double y)`  
  _public_

### class `ResultBuffer3d`

```java
static class ResultBuffer3d
```

#### Fields

- `double distance`  
  _public_
- `double distance2`  
  _public_
- `int hash`  
  _public_
- `int hash2`  
  _public_
- `int ix`  
  _public_
- `int ix2`  
  _public_
- `int iy`  
  _public_
- `int iy2`  
  _public_
- `int iz`  
  _public_
- `int iz2`  
  _public_
- `double x`  
  _public_
- `double x2`  
  _public_
- `double y`  
  _public_
- `double y2`  
  _public_
- `double z`  
  _public_
- `double z2`  
  _public_

#### Methods / Constructors

- **ctor** `if(distance < this.distance)`
- **ctor** `if(distance < this.distance)`
- **method** `else if(distance < this.distance2)`
- **method** `void register(int hash, int ix, int iy, int iz, double distance, double x, double y, double z)`  
  _public_
- **method** `void register2(int hash, int ix, int iy, int iz, double distance, double x, double y, double z)`  
  _public_

### class `Bounds2d`

```java
static class Bounds2d
```

#### Fields

- `double maxX`  
  _public_
- `double maxY`  
  _public_
- `double minX`  
  _public_
- `double minY`  
  _public_

#### Methods / Constructors

- **method** `void assign(double minX, double minY, double maxX, double maxY)`  
  _public_
- **method** `boolean contains(double x, double y)`  
  _public_
- **ctor** `return(x >= this.minX && x <= this.maxX && y >= this.minY && y <= this.maxY)`

