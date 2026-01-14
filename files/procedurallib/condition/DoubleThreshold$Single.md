# procedurallib/condition/DoubleThreshold$Single.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/condition/DoubleThreshold$Single.java`

## Types

### class `Single`

```java
public class Single implements IDoubleThreshold /* */
```

#### Fields

- `double halfRange`  
  _final_
- `double max`  
  _final_
- `double min`  
  _final_
- `double t0`
- `double t1`

#### Methods / Constructors

- **method** `boolean eval(double d)`  
  _public_
- **method** `boolean eval(double d, double factor)`  
  _public_
- **ctor** `return(this.min <= d && d <= this.max)`
- **ctor** `return(t0 <= d && d <= t1)`
- **method** `public Single(double min, double max)`
- **method** `String toString()`  
  _public_

