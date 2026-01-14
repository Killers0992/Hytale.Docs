# procedurallib/logic/MeshNoise.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/MeshNoise.java`

## Types

### class `MeshNoise`

```java
public class MeshNoise implements NoiseFunction /* */
```

#### Fields

- `int _x`
- `int _y`
- `Vector2i[] ADJACENT_CELLS`  
  _final_
- `int c`
- `DoubleArray.Double2 cell`
- `int cellHash`
- `double cellX`
- `double cellY`
- `double centerX`
- `double centerY`
- `int cx`
- `int cy`
- `double d`
- `IIntCondition density`  
  _final_
- `double distance`
- `double distance`
- `double dx`
- `double dy`
- `double jitterX`  
  _final_
- `double jitterY`  
  _final_
- `double lowest`
- `double lx`
- `double ly`
- `double qX`
- `double qY`
- `double rx`
- `double ry`
- `double t`
- `double thickness`  
  _final_
- `double thickness`
- `double thicknessSquared`  
  _final_
- `DoubleArray.Double2 vec`
- `int vecHash`
- `double vecX`
- `double vecY`
- `double vx`
- `double vy`
- `int xi`
- `int xr`
- `int yi`
- `int yr`

#### Methods / Constructors

- **ctor** `fastFloor(x)`
- **ctor** `fastFloor(y)`
- **ctor** `for(int c = 0; c < 8; c++)`
- **ctor** `for(Vector2i v : ADJACENT_CELLS)`
- **method** `double get(int seed, int offsetSeed, double x, double y)`  
  _public_
- **method** `double get(int seed, int offsetSeed, double x, double y, double z)`  
  _public_
- **ctor** `getHash(offsetSeed, xr, yr)`
- **ctor** `getHash(offsetSeed, xi, yi)`
- **ctor** `if(ry >= thickness)`
- **ctor** `if(rx < 1.0D - thickness)`
- **ctor** `if(t < 0.0D)`
- **method** `else if(t > 1.0D)`
- **ctor** `if(lowest != this.thicknessSquared)`
- **method** `public MeshNoise(IIntCondition density, double thickness, double jitterX, double jitterY)`
- **ctor** `sqrt(lowest)`
- **ctor** `switch(c)`
- **method** `new UnsupportedOperationException("3d not supported")`

