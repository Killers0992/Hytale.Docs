# builtin/hytalegenerator/fields/noise/SimplexNoiseField.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/fields/noise/SimplexNoiseField.java`

## Types

### class `SimplexNoiseField`

```java
public class SimplexNoiseField extends NoiseField /* */
```

#### Fields

- `double frequency`
- `SimplexNoiseField g`
- `return g`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int j`
- `double maxAmplitude`
- `double normalizer`  
  _final_
- `int numberOfOctaves`  
  _final_
- `< numberOfOctaves`
- `< numberOfOctaves`
- `int numberOfOctaves`  
  _private_
- `double[] octaveAmplitude`  
  _final_
- `double octaveAmplitudeMultiplier`  
  _private_
- `double[] octaveFrequency`  
  _final_
- `double octaveFrequencyMultiplier`  
  _private_
- `double octaveW`
- `double octaveX`
- `double octaveX`
- `double octaveX`
- `double octaveX`
- `double octaveY`
- `double octaveY`
- `double octaveY`
- `double octaveZ`
- `double octaveZ`
- `double[] offsetW`  
  _final_
- `double[] offsetX`  
  _final_
- `double[] offsetY`  
  _final_
- `double[] offsetZ`  
  _final_
- `Random rand`
- `double scaleW`  
  _private_
- `double scaleX`  
  _private_
- `double scaleY`  
  _private_
- `double scaleZ`  
  _private_
- `long seed`  
  _final_
- `long seed`  
  _private_
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `double value`
- `return value`
- `double value`
- `return value`
- `double value`
- `return value`
- `double value`
- `return value`

#### Methods / Constructors

- **method** `SimplexNoiseField build()`  
  _public_
- **method** `Builder builder()`  
  _static_
- **method** `new Builder()`
- **ctor** `for(int i = 0; i < numberOfOctaves; i++)`
- **ctor** `for(int j = 0; j < numberOfOctaves; j++)`
- **ctor** `for(int i = 0; i < this.numberOfOctaves; i++)`
- **ctor** `for(int i = 0; i < this.numberOfOctaves; i++)`
- **ctor** `for(int i = 0; i < this.numberOfOctaves; i++)`
- **ctor** `for(int i = 0; i < this.numberOfOctaves; i++)`
- **method** `long getSeed()`  
  _public_
- **method** `new IllegalArgumentException("octaves can't be smaller than 1")`
- **method** `new IllegalArgumentException("invalid number")`
- **method** `new Random(seed)`
- **ctor** `setScale(this.scaleX, this.scaleY, this.scaleZ, this.scaleW)`
- **method** `public SimplexNoiseField(long seed, double octaveAmplitudeMultiplier, double octaveFrequencyMultiplier, int numberOfOctaves)`
- **method** `new SimplexNoiseField(this.seed, this.octaveAmplitudeMultiplier, this.octaveFrequencyMultiplier, this.numberOfOctaves)`
- **method** `double valueAt(double x, double y, double z, double w)`  
  _public_
- **method** `double valueAt(double x, double y, double z)`  
  _public_
- **method** `double valueAt(double x, double y)`  
  _public_
- **method** `double valueAt(double x)`  
  _public_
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

### class `Builder`

```java
static class Builder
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

