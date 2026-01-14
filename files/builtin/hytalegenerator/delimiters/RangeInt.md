# builtin/hytalegenerator/delimiters/RangeInt.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/delimiters/RangeInt.java`

## Types

### class `RangeInt`

```java
public class RangeInt
```

#### Fields

- `int maxExclusive`  
  _final_
- `int minInclusive`  
  _final_

#### Methods / Constructors

- **method** `boolean contains(int value)`  
  _public_
- **method** `int getMaxExclusive()`  
  _public_
- **method** `int getMinInclusive()`  
  _public_
- **method** `public RangeInt(int minInclusive, int maxExclusive)`
- **ctor** `return(this.minInclusive <= value && this.maxExclusive > value)`

