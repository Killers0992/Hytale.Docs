# builtin/hytalegenerator/chunkgenerator/ChunkRequest.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/chunkgenerator/ChunkRequest.java`

## Types

### class `ChunkRequest`

```java
final class ChunkRequest extends Record
```

### class `GeneratorProfile`

```java
final class GeneratorProfile
```

#### Fields

- `return false`
- `int seed`  
  _private_
- `Transform spawnPosition`  
  _final_
- `GeneratorProfile that`
- `return true`
- `String worldStructureName`  
  _final_

#### Methods / Constructors

- **method** `boolean equals(Object obj)`  
  _public_
- **method** `public GeneratorProfile(@Nonnull String worldStructureName, @Nonnull Transform spawnPosition, int seed)`
- **method** `int hashCode()`  
  _public_
- **method** `int seed()`  
  _public_
- **method** `void setSeed(int seed)`  
  _public_
- **method** `Transform spawnPosition()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String worldStructureName()`  
  _public_

### class `Arguments`

```java
final class Arguments extends Record
```

#### Fields

- `long index`  
  _final_
- `int seed`  
  _final_
- `LongPredicate stillNeeded`  
  _final_
- `int x`  
  _final_
- `int z`  
  _final_

#### Methods / Constructors

- **method** `public Arguments(int seed, long index, int x, int z, @Nullable LongPredicate stillNeeded)`
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `long index()`  
  _public_
- **method** `int seed()`  
  _public_
- **method** `LongPredicate stillNeeded()`  
  _public_
- **method** `String toString()`  
  _final_
- **method** `int x()`  
  _public_
- **method** `int z()`  
  _public_

