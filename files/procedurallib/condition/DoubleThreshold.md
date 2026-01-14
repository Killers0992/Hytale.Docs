# procedurallib/condition/DoubleThreshold.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/condition/DoubleThreshold.java`

## Types

### class `DoubleThreshold`

```java
public class DoubleThreshold
```

#### Fields

- `return false`
- `return false`
- `double halfRange`  
  _final_
- `double max`  
  _final_
- `double min`  
  _final_
- `DoubleThreshold.Single[] singles`  
  _final_
- `double t0`
- `double t1`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `boolean eval(double d)`  
  _public_
- **method** `boolean eval(double d, double factor)`  
  _public_
- **method** `boolean eval(double d)`  
  _public_
- **method** `boolean eval(double d, double factor)`  
  _public_
- **ctor** `for(DoubleThreshold.Single single : this.singles)`
- **ctor** `for(DoubleThreshold.Single single : this.singles)`
- **method** `public Multiple(DoubleThreshold.Single[] singles)`
- **ctor** `return(this.min <= d && d <= this.max)`
- **ctor** `return(t0 <= d && d <= t1)`
- **method** `public Single(double min, double max)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `Single`

```java
static class Single implements IDoubleThreshold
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

### class `Multiple`

```java
static class Multiple implements IDoubleThreshold /* */
```

#### Fields

- `return false`
- `return false`
- `DoubleThreshold.Single[] singles`  
  _final_
- `return true`
- `return true`

#### Methods / Constructors

- **method** `boolean eval(double d)`  
  _public_
- **method** `boolean eval(double d, double factor)`  
  _public_
- **ctor** `for(DoubleThreshold.Single single : this.singles)`
- **ctor** `for(DoubleThreshold.Single single : this.singles)`
- **method** `public Multiple(DoubleThreshold.Single[] singles)`
- **method** `String toString()`  
  _public_

