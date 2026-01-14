# server/worldgen/container/TintContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/container/TintContainer.java`

## Types

### class `TintContainer`

```java
public class TintContainer
```

#### Fields

- `IWeightedMap<Integer> colorMapping`  
  _final_
- `DefaultTintContainerEntry defaultEntry`  
  _final_
- `List<TintContainerEntry> entries`  
  _final_
- `int i`
- `ICoordinateCondition mapCondition`  
  _final_
- `NoiseProperty valueNoise`  
  _final_

#### Methods / Constructors

- **method** `public DefaultTintContainerEntry(IWeightedMap<Integer> colorMapping, NoiseProperty valueNoise)`
- **ctor** `eval(seed, x, z)`
- **ctor** `for(int i = 0; i < this.entries.size()`
- **method** `int getTintColorAt(int seed, int x, int z)`  
  _public_
- **ctor** `getTintColorAt(seed, x, z)`
- **ctor** `getTintColorAt(seed, x, z)`
- **method** `int getTintColorAt(int seed, int x, int z)`  
  _public_
- **ctor** `intValue()`
- **method** `boolean shouldGenerate(int seed, int x, int z)`  
  _public_
- **method** `public TintContainer(DefaultTintContainerEntry defaultEntry, List<TintContainerEntry> entries)`
- **method** `public TintContainerEntry(IWeightedMap<Integer> colorMapping, NoiseProperty valueNoise, ICoordinateCondition mapCondition)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `DefaultTintContainerEntry`

```java
static class DefaultTintContainerEntry extends TintContainerEntry /* */
```

#### Methods / Constructors

- **method** `public DefaultTintContainerEntry(IWeightedMap<Integer> colorMapping, NoiseProperty valueNoise)`
- **method** `String toString()`  
  _public_

### class `TintContainerEntry`

```java
static class TintContainerEntry
```

#### Fields

- `IWeightedMap<Integer> colorMapping`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `NoiseProperty valueNoise`  
  _final_

#### Methods / Constructors

- **ctor** `eval(seed, x, z)`
- **method** `int getTintColorAt(int seed, int x, int z)`  
  _public_
- **ctor** `intValue()`
- **method** `boolean shouldGenerate(int seed, int x, int z)`  
  _public_
- **method** `public TintContainerEntry(IWeightedMap<Integer> colorMapping, NoiseProperty valueNoise, ICoordinateCondition mapCondition)`
- **method** `String toString()`  
  _public_

