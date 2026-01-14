# server/worldgen/zoom/PixelDistanceProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/zoom/PixelDistanceProvider.java`

## Types

### class `PixelDistanceProvider`

```java
public class PixelDistanceProvider
```

#### Fields

- `int cellsX`  
  _final_
- `int cellsY`  
  _final_
- `int cellX`
- `int cellX`
- `int cellY`
- `int color`
- `double dist`
- `double dist`
- `double distance`
- `return distance`
- `double distSq`
- `return distSq`
- `double dx`
- `double dy`
- `int height`  
  _final_
- `PixelProvider image`  
  _final_
- `IntOpenHashSet intOpenHashSet`
- `int ix`
- `int ix`
- `int ix`
- `int iy`
- `int iy`
- `int iy`
- `< maxX`
- `< maxY`
- `int minX`
- `int minY`
- `int offsetX`
- `int offsetX`
- `int offsetY`
- `int pixel`  
  _final_
- `IntSet pixels`  
  _final_
- `IntSet pixels`  
  _final_
- `IPixelSet pixelSet`
- `int px`
- `int py`
- `IPixelSet[] table`  
  _final_
- `int TABLE_SIZE`  
  _final_
- `int width`  
  _final_
- `int x`
- `return x`
- `int y`
- `return y`

#### Methods / Constructors

- **method** `int cellIndex(int cellX, int cellY)`  
  _protected_
- **ctor** `clampX(px)`
- **method** `int clampX(int x)`  
  _protected_
- **ctor** `clampY(py)`
- **method** `int clampY(int y)`  
  _protected_
- **method** `boolean contains(int param1Int)`
- **method** `boolean contains(int pixel)`  
  _public_
- **method** `boolean contains(int pixel)`  
  _public_
- **ctor** `contains(pixel)`
- **method** `double distanceSqToDifferentPixel(double ox, double oy, int px, int py)`  
  _public_
- **ctor** `distanceSqToDiffInSeq(ox, oy, color, ix, iy)`
- **method** `double distanceSqToDiffInSeq(double ox, double oy, int pixel, int cellX, int cellY)`  
  _protected_
- **ctor** `distanceSqToPixel(ox, oy, px, py)`
- **method** `double distanceSqToPixel(double ox, double oy, int px, int py)`  
  _static_
- **ctor** `for(int ix = minX; ix < maxX; ix++)`
- **ctor** `for(int iy = minY; iy < maxY; iy++)`
- **ctor** `for(int ix = 0; ix < 8; ix++)`
- **ctor** `for(int iy = 0; iy < 8; iy++)`
- **ctor** `for(int cellX = 0; cellX < this.cellsX; cellX++)`
- **ctor** `for(int cellY = 0; cellY < this.cellsY; cellY++)`
- **ctor** `for(int ix = 0; ix < 8; ix++)`
- **ctor** `for(int iy = 0; iy < 8; iy++)`
- **method** `IntSet getColors()`  
  _public_
- **ctor** `getHeight()`
- **ctor** `getPixel(px, py)`
- **ctor** `getWidth()`
- **method** `boolean hasDifferentPixel(int cellX, int cellY, int pixel)`  
  _protected_
- **ctor** `if(dist < distance)`
- **ctor** `if(dist < distSq)`
- **ctor** `if(x < this.width && y < this.height)`
- **method** `new IntOpenHashSet()`
- **method** `new IntOpenHashSet()`
- **ctor** `min(cellX + 2, this.cellsX)`
- **ctor** `min(cellY + 2, this.cellsY)`
- **ctor** `MultiplePixelSet(IntSet pixels)`
- **method** `public PixelDistanceProvider(@Nonnull PixelProvider image)`
- **ctor** `prepareSegmentTable()`
- **method** `void prepareSegmentTable()`  
  _private_
- **ctor** `return(this.pixel == pixel)`
- **ctor** `SinglePixelSet(int pixel)`
- **method** `int size()`
- **method** `int size()`  
  _public_
- **method** `int size()`  
  _public_
- **ctor** `size()`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### interface `IPixelSet`

```java
static interface IPixelSet
```

#### Methods / Constructors

- **method** `boolean contains(int param1Int)`
- **method** `int size()`

### class `SinglePixelSet`

```java
static class SinglePixelSet implements IPixelSet
```

#### Fields

- `int pixel`  
  _final_

#### Methods / Constructors

- **method** `boolean contains(int pixel)`  
  _public_
- **ctor** `return(this.pixel == pixel)`
- **ctor** `SinglePixelSet(int pixel)`
- **method** `int size()`  
  _public_
- **method** `String toString()`  
  _public_

### class `MultiplePixelSet`

```java
static class MultiplePixelSet implements IPixelSet /* */
```

#### Fields

- `IntSet pixels`  
  _final_

#### Methods / Constructors

- **method** `boolean contains(int pixel)`  
  _public_
- **ctor** `contains(pixel)`
- **ctor** `MultiplePixelSet(IntSet pixels)`
- **method** `int size()`  
  _public_
- **ctor** `size()`
- **method** `String toString()`  
  _public_

