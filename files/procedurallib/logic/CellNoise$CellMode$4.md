# procedurallib/logic/CellNoise$CellMode$4.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/CellNoise$CellMode$4.java`

## Types

### class `null`

```java
class null implements CellNoise.CellFunction /* */
```

#### Fields

- `float angle`
- `double ax`
- `double ay`
- `double bx`
- `double by`
- `double distance`
- `double distance2`
- `float dx`
- `float dy`
- `int side`

#### Methods / Constructors

- **ctor** `cos(angle)`
- **ctor** `distanceToInfLineSq(x, y, ax, ay, bx, by)`
- **method** `double eval(int seed, int offsetSeed, double x, double y, @Nonnull ResultBuffer.ResultBuffer2d buffer, CellDistanceFunction cellFunction, NoiseProperty noiseLookup)`  
  _public_
- **method** `double eval(int seed, int offsetSeed, double x, double y, double z, ResultBuffer.ResultBuffer3d buffer, CellDistanceFunction cellFunction, NoiseProperty noiseLookup)`  
  _public_
- **ctor** `get(seed, buffer.x, buffer.y)`
- **method** `double getAngleNoise(int seed, int offsetSeed, @Nonnull ResultBuffer.ResultBuffer2d buffer, @Nullable NoiseProperty noiseProperty)`  
  _private_
- **ctor** `random(offsetSeed, buffer.ix, buffer.iy)`
- **ctor** `sideOfLine(x, y, ax, ay, bx, by)`
- **ctor** `sin(angle)`
- **method** `String toString()`  
  _public_
- **method** `new UnsupportedOperationException()`

