# procedurallib/property/SumNoiseProperty.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/property/SumNoiseProperty.java`

## Types

### class `SumNoiseProperty`

```java
public class SumNoiseProperty implements NoiseProperty /* */
```

#### Fields

- `Entry[] entries`  
  _final_
- `double factor`  
  _private_
- `NoiseProperty noiseProperty`  
  _private_
- `double val`
- `double val`

#### Methods / Constructors

- **method** `public Entry(NoiseProperty noiseProperty, double factor)`
- **ctor** `for(Entry entry : this.entries)`
- **ctor** `for(Entry entry : this.entries)`
- **method** `double get(int seed, double x, double y)`  
  _public_
- **method** `double get(int seed, double x, double y, double z)`  
  _public_
- **method** `Entry[] getEntries()`  
  _public_
- **method** `double getFactor()`  
  _public_
- **method** `NoiseProperty getNoiseProperty()`  
  _public_
- **ctor** `limit(val)`
- **ctor** `limit(val)`
- **method** `void setFactor(double factor)`  
  _public_
- **method** `void setNoiseProperty(NoiseProperty noiseProperty)`  
  _public_
- **method** `public SumNoiseProperty(Entry[] entries)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `Entry`

```java
static class Entry
```

#### Fields

- `double factor`  
  _private_
- `NoiseProperty noiseProperty`  
  _private_

#### Methods / Constructors

- **method** `public Entry(NoiseProperty noiseProperty, double factor)`
- **method** `double getFactor()`  
  _public_
- **method** `NoiseProperty getNoiseProperty()`  
  _public_
- **method** `void setFactor(double factor)`  
  _public_
- **method** `void setNoiseProperty(NoiseProperty noiseProperty)`  
  _public_
- **method** `String toString()`  
  _public_

