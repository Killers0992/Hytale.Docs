# server/worldgen/climate/UniqueClimateGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/climate/UniqueClimateGenerator.java`

## Types

### class `UniqueClimateGenerator`

```java
public class UniqueClimateGenerator
```

### class `Entry`

```java
final class Entry extends Record
```

### class `Unique`

```java
final class Unique extends Record
```

#### Fields

- `int color`  
  _final_
- `int dx`
- `int dy`
- `Unique[] EMPTY_ARRAY`  
  _final_
- `Vector2i pos`
- `CompletableFuture<Vector2i> position`  
  _final_
- `int radius`  
  _final_
- `int radius2`  
  _final_

#### Methods / Constructors

- **method** `int color()`  
  _public_
- **method** `boolean contains(int x, int y)`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `CompletableFuture<Vector2i> findZonePosition(int seed, Vector2i origin, @Nonnull Entry entry, @Nullable Unique parent, @Nonnull ClimateNoise noise, @Nonnull ClimateGraph graph)`  
  _static_
- **method** `int hashCode()`  
  _final_
- **ctor** `join()`
- **method** `CompletableFuture<Vector2i> position()`  
  _public_
- **ctor** `position()`
- **method** `int radius()`  
  _public_
- **method** `int radius2()`  
  _public_
- **ctor** `return(dx >= -this.radius && dy >= -this.radius && dx <= this.radius && dy <= this.radius && dx * dx + dy * dy <= this.radius2)`
- **ctor** `this(color, radius, radius * radius, position)`
- **method** `String toString()`  
  _final_
- **method** `public Unique(int color, int radius, int radius2, @Nonnull CompletableFuture<Vector2i> position)`
- **method** `public Unique(int color, int radius, @Nonnull CompletableFuture<Vector2i> position)`

