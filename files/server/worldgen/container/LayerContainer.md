# server/worldgen/container/LayerContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/container/LayerContainer.java`

## Types

### class `LayerContainer`

```java
public class LayerContainer
```

#### Fields

- `NoiseBlockArray blockArray`  
  _final_
- `DynamicLayer[] dynamicLayers`  
  _final_
- `T[] entries`  
  _final_
- `DynamicLayerEntry entry`
- `return entry`
- `int environmentId`  
  _final_
- `BlockFluidEntry filling`  
  _final_
- `int fillingEnvironment`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `IDoubleCoordinateSupplier max`  
  _final_
- `IDoubleCoordinateSupplier min`  
  _final_
- `return null`
- `return null`
- `IDoubleCoordinateSupplier offset`  
  _final_
- `StaticLayer[] staticLayers`  
  _final_

#### Methods / Constructors

- **method** `new BlockFluidEntry(filling, 0, 0)`
- **method** `public DynamicLayer(LayerContainer.DynamicLayerEntry[] entries, ICoordinateCondition mapCondition, int environmentId, IDoubleCoordinateSupplier offset)`
- **method** `public DynamicLayerEntry(NoiseBlockArray blockArray, ICoordinateCondition mapCondition)`
- **ctor** `eval(seed, x, z)`
- **ctor** `for(DynamicLayer layer : this.dynamicLayers)`
- **ctor** `for(T entry : this.entries)`
- **ctor** `get(seed, x, z)`
- **ctor** `get(seed, x, z)`
- **ctor** `getActiveEntry(seed, x, z)`
- **method** `T getActiveEntry(int seed, int x, int z)`  
  _public_
- **method** `NoiseBlockArray getBlockArray()`  
  _public_
- **method** `DynamicLayer[] getDynamicLayers()`  
  _public_
- **method** `int getEnvironmentId()`  
  _public_
- **method** `BlockFluidEntry getFilling()`  
  _public_
- **method** `int getFillingEnvironment()`  
  _public_
- **method** `int getMaxInt(int seed, int x, int z)`  
  _public_
- **method** `double getMaxValue(int seed, int x, int z)`  
  _public_
- **method** `int getMinInt(int seed, int x, int z)`  
  _public_
- **method** `double getMinValue(int seed, int x, int z)`  
  _public_
- **method** `int getOffset(int seed, int x, int z)`  
  _public_
- **method** `StaticLayer[] getStaticLayers()`  
  _public_
- **method** `BlockFluidEntry getTopBlockAt(int seed, int x, int z)`  
  _public_
- **ctor** `getTopBlockAt(seed, x, z)`
- **ctor** `if(entry != null)`
- **method** `boolean isActive(int seed, int x, int z)`  
  _public_
- **method** `public Layer(T[] entries, ICoordinateCondition mapCondition, int environmentId)`
- **method** `public LayerContainer(int filling, int fillingEnvironment, StaticLayer[] staticLayers, DynamicLayer[] dynamicLayers)`
- **method** `public LayerEntry(NoiseBlockArray blockArray, ICoordinateCondition mapCondition)`
- **method** `public StaticLayer(LayerContainer.StaticLayerEntry[] entries, ICoordinateCondition mapCondition, int environmentId)`
- **method** `public StaticLayerEntry(NoiseBlockArray blockArray, ICoordinateCondition mapCondition, IDoubleCoordinateSupplier min, IDoubleCoordinateSupplier max)`
- **ctor** `super(entries, mapCondition, environmentId)`
- **ctor** `super(entries, mapCondition, environmentId)`
- **ctor** `super(blockArray, mapCondition)`
- **ctor** `super(blockArray, mapCondition)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `Layer`

```java
static class Layer extends LayerEntry> /* */
```

#### Fields

- `T[] entries`  
  _final_
- `return entry`
- `int environmentId`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `return null`
- `return null`

#### Methods / Constructors

- **ctor** `for(T entry : this.entries)`
- **method** `T getActiveEntry(int seed, int x, int z)`  
  _public_
- **method** `int getEnvironmentId()`  
  _public_
- **method** `public Layer(T[] entries, ICoordinateCondition mapCondition, int environmentId)`
- **method** `String toString()`  
  _public_

### class `StaticLayer`

```java
static class StaticLayer extends Layer<StaticLayerEntry> /* */
```

#### Methods / Constructors

- **method** `public StaticLayer(LayerContainer.StaticLayerEntry[] entries, ICoordinateCondition mapCondition, int environmentId)`
- **ctor** `super(entries, mapCondition, environmentId)`
- **method** `String toString()`  
  _public_

### class `DynamicLayer`

```java
static class DynamicLayer extends Layer<DynamicLayerEntry> /* */
```

#### Fields

- `IDoubleCoordinateSupplier offset`  
  _final_

#### Methods / Constructors

- **method** `public DynamicLayer(LayerContainer.DynamicLayerEntry[] entries, ICoordinateCondition mapCondition, int environmentId, IDoubleCoordinateSupplier offset)`
- **method** `int getOffset(int seed, int x, int z)`  
  _public_
- **ctor** `super(entries, mapCondition, environmentId)`
- **method** `String toString()`  
  _public_

### class `LayerEntry`

```java
abstract class LayerEntry
```

#### Fields

- `NoiseBlockArray blockArray`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_

#### Methods / Constructors

- **ctor** `eval(seed, x, z)`
- **method** `NoiseBlockArray getBlockArray()`  
  _public_
- **method** `boolean isActive(int seed, int x, int z)`  
  _public_
- **method** `public LayerEntry(NoiseBlockArray blockArray, ICoordinateCondition mapCondition)`
- **method** `String toString()`  
  _public_

### class `StaticLayerEntry`

```java
static class StaticLayerEntry extends LayerEntry /* */
```

#### Fields

- `IDoubleCoordinateSupplier max`  
  _final_
- `IDoubleCoordinateSupplier min`  
  _final_

#### Methods / Constructors

- **ctor** `get(seed, x, z)`
- **ctor** `get(seed, x, z)`
- **method** `int getMaxInt(int seed, int x, int z)`  
  _public_
- **method** `double getMaxValue(int seed, int x, int z)`  
  _public_
- **method** `int getMinInt(int seed, int x, int z)`  
  _public_
- **method** `double getMinValue(int seed, int x, int z)`  
  _public_
- **method** `public StaticLayerEntry(NoiseBlockArray blockArray, ICoordinateCondition mapCondition, IDoubleCoordinateSupplier min, IDoubleCoordinateSupplier max)`
- **ctor** `super(blockArray, mapCondition)`
- **method** `String toString()`  
  _public_

### class `DynamicLayerEntry`

```java
static class DynamicLayerEntry extends LayerEntry /* */
```

#### Methods / Constructors

- **method** `public DynamicLayerEntry(NoiseBlockArray blockArray, ICoordinateCondition mapCondition)`
- **ctor** `super(blockArray, mapCondition)`
- **method** `String toString()`  
  _public_

