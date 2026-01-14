# server/worldgen/climate/util/DoubleMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/climate/util/DoubleMap.java`

## Types

### class `DoubleMap`

```java
public class DoubleMap
```

#### Fields

- `int height`  
  _final_
- `double[] values`  
  _final_
- `int width`  
  _final_

#### Methods / Constructors

- **method** `double at(int x, int y)`  
  _public_
- **method** `double at(int index)`  
  _public_
- **ctor** `clear()`
- **method** `void clear()`  
  _public_
- **method** `public DoubleMap(int width, int height)`
- **ctor** `fill(this.values, -1.0D)`
- **method** `int index(int x, int y)`  
  _public_
- **ctor** `return(index > -1 && index < this.values.length)`
- **method** `void set(int x, int y, double value)`  
  _public_
- **method** `void set(int index, double value)`  
  _public_
- **method** `boolean validate(int index)`  
  _public_

