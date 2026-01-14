# math/iterator/CircleSpiralIterator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/iterator/CircleSpiralIterator.java`

## Types

### class `CircleSpiralIterator`

```java
public class CircleSpiralIterator
```

#### Fields

- `int chunkX`  
  _private_
- `int chunkZ`  
  _private_
- `int diagRadius`
- `int dx`  
  _private_
- `int dz`  
  _private_
- `float halfFrom`
- `boolean hasNext`  
  _private_
- `long i`  
  _private_
- `int MAX_RADIUS`  
  _final_
- `long MAX_RADIUS_LONG`  
  _final_
- `long maxI`  
  _private_
- `long nextChunk`  
  _private_
- `long pos`
- `long radiusFromSq`  
  _private_
- `long radiusSq`
- `long radiusToSq`  
  _private_
- `long rx`
- `long rz`
- `boolean setup`  
  _private_
- `float sq`
- `int tempDx`
- `long widthFrom`
- `long widthTo`
- `int x`  
  _private_
- `int z`  
  _private_

#### Methods / Constructors

- **method** `int getCompletedRadius()`  
  _public_
- **method** `int getCurrentRadius()`  
  _public_
- **method** `boolean hasNext()`  
  _public_
- **ctor** `if(radiusFrom != 0)`
- **ctor** `if(radiusSq >= this.radiusFromSq && radiusSq <= this.radiusToSq)`
- **method** `new IllegalArgumentException("radiusFrom must be >= 0: " + radiusFrom)`
- **method** `new IllegalArgumentException("radiusTo must be > 0: " + radiusTo)`
- **method** `new IllegalArgumentException("radiusTo must be < MAX_RADIUS " + MAX_RADIUS + ": " + radiusTo)`
- **method** `new IllegalArgumentException("radiusFrom must be < radiusTo: " + radiusFrom + " -> " + radiusTo)`
- **method** `new IllegalStateException("SpiralIterator is not setup!")`
- **method** `new IllegalStateException("SpiralIterator is not setup!")`
- **ctor** `indexChunk(this.chunkX + this.x, this.chunkZ + this.z)`
- **method** `void init(int chunkX, int chunkZ, int radiusTo)`  
  _public_
- **ctor** `init(chunkX, chunkZ, 0, radiusTo)`
- **method** `void init(int chunkX, int chunkZ, int radiusFrom, int radiusTo)`  
  _public_
- **method** `long next()`  
  _public_
- **method** `new NoSuchElementException("No more positions inside the circle!")`
- **ctor** `prepareNext()`
- **ctor** `prepareNext()`
- **ctor** `prepareNext()`
- **method** `void prepareNext()`  
  _private_
- **method** `void reset()`  
  _public_
- **ctor** `while(!this.hasNext && this.i < this.maxI)`
- **ctor** `xOfChunkIndex(pos)`
- **ctor** `zOfChunkIndex(pos)`

