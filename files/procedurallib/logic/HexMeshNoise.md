# procedurallib/logic/HexMeshNoise.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/HexMeshNoise.java`

## Types

### class `HexMeshNoise`

```java
public class HexMeshNoise implements NoiseFunction
```

#### Fields

- `double adx`
- `double adx`
- `double ady`
- `double ady`
- `double ax`
- `double ax`
- `double ay`
- `double ay`
- `double bx`
- `double by`
- `int cx`
- `int cy`
- `double d`
- `IIntCondition density`  
  _final_
- `double distance`
- `double domainLocalThickness`
- `int hash`
- `int hash`
- `int hash`
- `CellJitter jitter`  
  _final_
- `boolean linesX`  
  _final_
- `boolean linesY`  
  _final_
- `boolean linesZ`  
  _final_
- `double nearest`
- `return nearest`
- `return nearest`
- `return nearest`
- `return nearest`
- `double px`
- `double px`
- `double px`
- `double py`
- `double py`
- `double py`
- `double thickness`  
  _final_
- `double thicknessSquared`  
  _final_
- `DoubleArray.Double2 vec`
- `DoubleArray.Double2 vec`
- `DoubleArray.Double2 vec`

#### Methods / Constructors

- **ctor** `checkConnections(offsetSeed, x, y, cx - 1, cy - 1, nearest)`
- **ctor** `checkConnections(offsetSeed, x, y, cx - 1, cy + 0, nearest)`
- **ctor** `checkConnections(offsetSeed, x, y, cx + 1, cy + 0, nearest)`
- **ctor** `checkConnections(offsetSeed, x, y, cx + 0, cy - 1, nearest)`
- **ctor** `checkConnections(offsetSeed, x, y, cx + 0, cy + 1, nearest)`
- **method** `double checkConnections(int offsetSeed, double x, double y, int cx, int cy, double nearest)`  
  _protected_
- **ctor** `checkDiagonalConnections(offsetSeed, x, y, cx + 0, cy + 0, nearest)`
- **ctor** `checkDiagonalConnections(offsetSeed, x, y, cx + 0, cy - 1, nearest)`
- **ctor** `checkDiagonalConnections(offsetSeed, x, y, cx + 0, cy + 1, nearest)`
- **ctor** `checkDiagonalConnections(offsetSeed, x, y, cx - 1, cy + 0, nearest)`
- **ctor** `checkDiagonalConnections(offsetSeed, x, y, cx - 1, cy - 1, nearest)`
- **method** `double checkDiagonalConnections(int offsetSeed, double x, double y, int cx, int cy, double nearest)`  
  _protected_
- **method** `double dist2Cell(int offsetSeed, double x, double y, double adx, double ady, double ax, double ay, int cx, int cy)`  
  _protected_
- **ctor** `distanceToLineSq(x, y, ax, ay, bx, by, adx, ady, bx - ax, by - ay)`
- **method** `double get(int seed, int offsetSeed, double x, double y)`  
  _public_
- **method** `double get(int seed, int offsetSeed, double x, double y, double z)`  
  _public_
- **ctor** `getHash(offsetSeed, cx, cy)`
- **ctor** `getHash(offsetSeed, cx, cy)`
- **ctor** `getHash(offsetSeed, cx, cy)`
- **ctor** `getPointX(cx, vec)`
- **ctor** `getPointX(cx, vec)`
- **ctor** `getPointX(cx, vec)`
- **ctor** `getPointY(cy, vec)`
- **ctor** `getPointY(cy, vec)`
- **ctor** `getPointY(cy, vec)`
- **method** `public HexMeshNoise(IIntCondition density, double thickness, CellJitter jitter, boolean linesX, boolean linesY, boolean linesZ)`
- **ctor** `if(this.linesZ)`
- **ctor** `if(nearest < this.thicknessSquared)`
- **ctor** `if(this.linesX)`
- **ctor** `if(this.linesY)`
- **ctor** `scale(thickness)`
- **ctor** `scale(x)`
- **ctor** `scale(y)`
- **ctor** `sqrt(nearest)`
- **ctor** `toGridX(x, y)`
- **ctor** `toGridY(x, y)`
- **ctor** `toHexX(px, py)`
- **ctor** `toHexX(px, py)`
- **ctor** `toHexX(px, py)`
- **ctor** `toHexY(px, py)`
- **ctor** `toHexY(px, py)`
- **ctor** `toHexY(px, py)`
- **method** `new UnsupportedOperationException("3d not supported")`

