# server/worldgen/biome/BiomeInterpolation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/biome/BiomeInterpolation.java`

## Types

### class `BiomeInterpolation`

```java
public class BiomeInterpolation
```

#### Fields

- `Int2IntMap biomeRadii2`  
  _final_
- `BiomeInterpolation DEFAULT`  
  _final_
- `return DEFAULT`
- `Int2IntMap EMPTY_MAP`  
  _final_
- `int radius`  
  _final_

#### Methods / Constructors

- **method** `new BiomeInterpolation(5, EMPTY_MAP)`
- **method** `protected BiomeInterpolation(int radius, Int2IntMap biomeRadii2)`
- **method** `new BiomeInterpolation(radius, biomeRadii2)`
- **method** `BiomeInterpolation create(int radius, @Nonnull Int2IntMap biomeRadii2)`  
  _static_
- **ctor** `defaultReturnValue(radius * radius)`
- **method** `int defaultReturnValue()`  
  _public_
- **method** `new EmptyInt2IntMap()`
- **ctor** `get(biome)`
- **method** `int get(int k)`  
  _public_
- **method** `int getBiomeRadius2(int biome)`  
  _public_
- **method** `int getRadius()`  
  _public_
- **method** `String toString()`  
  _public_

### class `EmptyInt2IntMap`

```java
static class EmptyInt2IntMap extends Int2IntMaps.EmptyMap /* */
```

#### Methods / Constructors

- **method** `int defaultReturnValue()`  
  _public_
- **method** `int get(int k)`  
  _public_

