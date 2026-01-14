# builtin/hytalegenerator/fields/noise/SimplexNoiseField$Builder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/fields/noise/SimplexNoiseField$Builder.java`

## Types

### class `Builder`

```java
public class Builder
```

#### Fields

- `SimplexNoiseField g`
- `return g`
- `int numberOfOctaves`  
  _private_
- `double octaveAmplitudeMultiplier`  
  _private_
- `double octaveFrequencyMultiplier`  
  _private_
- `double scaleW`  
  _private_
- `double scaleX`  
  _private_
- `double scaleY`  
  _private_
- `double scaleZ`  
  _private_
- `long seed`  
  _private_
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`

#### Methods / Constructors

- **method** `SimplexNoiseField build()`  
  _public_
- **method** `new IllegalArgumentException("invalid number")`
- **ctor** `setScale(this.scaleX, this.scaleY, this.scaleZ, this.scaleW)`
- **method** `new SimplexNoiseField(this.seed, this.octaveAmplitudeMultiplier, this.octaveFrequencyMultiplier, this.numberOfOctaves)`
- **method** `Builder withAmplitudeMultiplier(double a)`  
  _public_
- **method** `Builder withFrequencyMultiplier(double f)`  
  _public_
- **method** `Builder withNumberOfOctaves(int n)`  
  _public_
- **method** `Builder withScale(double s)`  
  _public_
- **method** `Builder withScale(double x, double y, double z, double w)`  
  _public_
- **method** `Builder withSeed(long s)`  
  _public_

