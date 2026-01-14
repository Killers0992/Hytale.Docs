# server/worldgen/container/EnvironmentContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/container/EnvironmentContainer.java`

## Types

### class `EnvironmentContainer`

```java
public class EnvironmentContainer
```

#### Fields

- `DefaultEnvironmentContainerEntry defaultEntry`  
  _final_
- `EnvironmentContainerEntry[] EMPTY_ARRAY`  
  _final_
- `EnvironmentContainerEntry[] entries`  
  _final_
- `IWeightedMap<Integer> environmentMapping`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `NoiseProperty valueNoise`  
  _final_

#### Methods / Constructors

- **method** `public DefaultEnvironmentContainerEntry(IWeightedMap<Integer> environmentMapping, NoiseProperty valueNoise)`
- **method** `public EnvironmentContainer(DefaultEnvironmentContainerEntry defaultEntry, EnvironmentContainerEntry[] entries)`
- **method** `public EnvironmentContainerEntry(IWeightedMap<Integer> environmentMapping, NoiseProperty valueNoise, ICoordinateCondition mapCondition)`
- **ctor** `eval(seed, x, z)`
- **ctor** `for(EnvironmentContainerEntry entry : this.entries)`
- **method** `int getEnvironmentAt(int seed, int x, int z)`  
  _public_
- **ctor** `getEnvironmentAt(seed, x, z)`
- **ctor** `getEnvironmentAt(seed, x, z)`
- **method** `int getEnvironmentAt(int seed, int x, int z)`  
  _public_
- **ctor** `intValue()`
- **method** `boolean shouldGenerate(int seed, int x, int z)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `DefaultEnvironmentContainerEntry`

```java
static class DefaultEnvironmentContainerEntry extends EnvironmentContainerEntry
```

#### Methods / Constructors

- **method** `public DefaultEnvironmentContainerEntry(IWeightedMap<Integer> environmentMapping, NoiseProperty valueNoise)`
- **method** `String toString()`  
  _public_

### class `EnvironmentContainerEntry`

```java
static class EnvironmentContainerEntry
```

#### Fields

- `EnvironmentContainerEntry[] EMPTY_ARRAY`  
  _final_
- `IWeightedMap<Integer> environmentMapping`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `NoiseProperty valueNoise`  
  _final_

#### Methods / Constructors

- **method** `public EnvironmentContainerEntry(IWeightedMap<Integer> environmentMapping, NoiseProperty valueNoise, ICoordinateCondition mapCondition)`
- **ctor** `eval(seed, x, z)`
- **method** `int getEnvironmentAt(int seed, int x, int z)`  
  _public_
- **ctor** `intValue()`
- **method** `boolean shouldGenerate(int seed, int x, int z)`  
  _public_
- **method** `String toString()`  
  _public_

