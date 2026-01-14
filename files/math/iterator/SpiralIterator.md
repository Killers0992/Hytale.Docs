# math/iterator/SpiralIterator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/iterator/SpiralIterator.java`

## Types

### class `SpiralIterator`

```java
public class SpiralIterator
```

#### Fields

- `long chunkCoordinates`
- `return chunkCoordinates`
- `int chunkX`  
  _private_
- `int chunkZ`  
  _private_
- `int dx`  
  _private_
- `int dz`  
  _private_
- `long i`  
  _private_
- `int k`
- `int m`
- `int m1`
- `int m2`
- `int MAX_RADIUS`  
  _final_
- `long MAX_RADIUS_LONG`  
  _final_
- `long maxI`  
  _private_
- `long pos`
- `boolean setup`  
  _private_
- `int t`
- `int tempDx`
- `long widthFrom`
- `long widthTo`
- `int x`  
  _private_
- `int z`  
  _private_

#### Methods / Constructors

- **method** `int getChunkX()`  
  _public_
- **method** `int getChunkZ()`  
  _public_
- **method** `int getCompletedRadius()`  
  _public_
- **method** `int getCurrentRadius()`  
  _public_
- **method** `int getDx()`  
  _public_
- **method** `int getDz()`  
  _public_
- **method** `long getIndex()`  
  _public_
- **method** `long getMaxIndex()`  
  _public_
- **method** `long getPosFromIndex(int index)`  
  _static_
- **method** `int getX()`  
  _public_
- **method** `int getZ()`  
  _public_
- **method** `boolean hasNext()`  
  _public_
- **ctor** `if(radiusFrom != 0)`
- **ctor** `if(index < m1)`
- **ctor** `if(index < m2)`
- **ctor** `if(index >= m - t)`
- **method** `new IllegalArgumentException("radiusFrom must be >= 0: " + radiusFrom)`
- **method** `new IllegalArgumentException("radiusTo must be > 0: " + radiusTo)`
- **method** `new IllegalArgumentException("radiusTo must be < MAX_RADIUS " + MAX_RADIUS + ": " + radiusTo)`
- **method** `new IllegalArgumentException("radiusFrom must be < radiusTo: " + radiusFrom + " -> " + radiusTo)`
- **method** `new IllegalArgumentException("Index mus be >= 0")`
- **method** `new IllegalStateException("SpiralIterator is not setup!")`
- **ctor** `indexChunk(this.chunkX + this.x, this.chunkZ + this.z)`
- **ctor** `indexChunk(k - m - index, -k)`
- **ctor** `indexChunk(-k, -k + m - index)`
- **ctor** `indexChunk(-k + m - index, k)`
- **ctor** `indexChunk(k, k - m - index - t)`
- **ctor** `init(chunkX, chunkZ, radius)`
- **ctor** `init(chunkX, chunkZ, radiusFrom, radiusTo)`
- **method** `void init(int chunkX, int chunkZ, int radiusTo)`  
  _public_
- **ctor** `init(chunkX, chunkZ, 0, radiusTo)`
- **method** `void init(int chunkX, int chunkZ, int radiusFrom, int radiusTo)`  
  _public_
- **method** `boolean isSetup()`  
  _public_
- **method** `long next()`  
  _public_
- **method** `void reset()`  
  _public_
- **ctor** `return(this.i < this.maxI)`
- **method** `public SpiralIterator(int chunkX, int chunkZ, int radius)`
- **method** `public SpiralIterator()`
- **method** `public SpiralIterator(int chunkX, int chunkZ, int radiusFrom, int radiusTo)`
- **ctor** `xOfChunkIndex(pos)`
- **ctor** `zOfChunkIndex(pos)`

