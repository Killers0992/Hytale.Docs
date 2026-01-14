# procedurallib/random/CoordinateRandomizer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/random/CoordinateRandomizer.java`

## Types

### class `CoordinateRandomizer`

```java
public class CoordinateRandomizer implements ICoordinateRandomizer /* */
```

#### Fields

- `double amplitude`  
  _protected_
- `ICoordinateRandomizer EMPTY_RANDOMIZER`  
  _final_
- `double offsetX`
- `double offsetX`
- `double offsetY`
- `double offsetY`
- `double offsetZ`
- `NoiseProperty property`  
  _protected_
- `return x`
- `return x`
- `AmplitudeNoiseProperty[] xNoise`  
  _final_
- `return y`
- `return y`
- `AmplitudeNoiseProperty[] yNoise`  
  _final_
- `return z`
- `AmplitudeNoiseProperty[] zNoise`  
  _final_

#### Methods / Constructors

- **method** `public AmplitudeNoiseProperty(NoiseProperty property, double amplitude)`
- **method** `public CoordinateRandomizer(AmplitudeNoiseProperty[] xNoise, AmplitudeNoiseProperty[] yNoise, AmplitudeNoiseProperty[] zNoise)`
- **method** `new EmptyCoordinateRandomizer()`
- **ctor** `for(AmplitudeNoiseProperty property : this.xNoise)`
- **ctor** `for(AmplitudeNoiseProperty property : this.yNoise)`
- **ctor** `for(AmplitudeNoiseProperty property : this.xNoise)`
- **ctor** `for(AmplitudeNoiseProperty property : this.yNoise)`
- **ctor** `for(AmplitudeNoiseProperty property : this.zNoise)`
- **method** `double getAmplitude()`  
  _public_
- **method** `NoiseProperty getProperty()`  
  _public_
- **method** `AmplitudeNoiseProperty[] getXNoise()`  
  _public_
- **method** `AmplitudeNoiseProperty[] getYNoise()`  
  _public_
- **method** `AmplitudeNoiseProperty[] getZNoise()`  
  _public_
- **method** `double randomDoubleX(int seed, double x, double y)`  
  _public_
- **method** `double randomDoubleX(int seed, double x, double y, double z)`  
  _public_
- **method** `double randomDoubleX(int seed, double x, double y)`  
  _public_
- **method** `double randomDoubleX(int seed, double x, double y, double z)`  
  _public_
- **method** `double randomDoubleY(int seed, double x, double y)`  
  _public_
- **method** `double randomDoubleY(int seed, double x, double y, double z)`  
  _public_
- **method** `double randomDoubleY(int seed, double x, double y)`  
  _public_
- **method** `double randomDoubleY(int seed, double x, double y, double z)`  
  _public_
- **method** `double randomDoubleZ(int seed, double x, double y, double z)`  
  _public_
- **method** `double randomDoubleZ(int seed, double x, double y, double z)`  
  _public_
- **method** `void setAmplitude(double amplitude)`  
  _public_
- **method** `void setProperty(NoiseProperty property)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `AmplitudeNoiseProperty`

```java
static class AmplitudeNoiseProperty
```

#### Fields

- `double amplitude`  
  _protected_
- `NoiseProperty property`  
  _protected_

#### Methods / Constructors

- **method** `public AmplitudeNoiseProperty(NoiseProperty property, double amplitude)`
- **method** `double getAmplitude()`  
  _public_
- **method** `NoiseProperty getProperty()`  
  _public_
- **method** `void setAmplitude(double amplitude)`  
  _public_
- **method** `void setProperty(NoiseProperty property)`  
  _public_
- **method** `String toString()`  
  _public_

### class `EmptyCoordinateRandomizer`

```java
static class EmptyCoordinateRandomizer implements ICoordinateRandomizer /* */
```

#### Fields

- `return x`
- `return x`
- `return y`
- `return y`
- `return z`

#### Methods / Constructors

- **method** `double randomDoubleX(int seed, double x, double y)`  
  _public_
- **method** `double randomDoubleX(int seed, double x, double y, double z)`  
  _public_
- **method** `double randomDoubleY(int seed, double x, double y)`  
  _public_
- **method** `double randomDoubleY(int seed, double x, double y, double z)`  
  _public_
- **method** `double randomDoubleZ(int seed, double x, double y, double z)`  
  _public_
- **method** `String toString()`  
  _public_

