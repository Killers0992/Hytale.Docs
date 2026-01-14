# server/worldgen/cave/CaveType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/CaveType.java`

## Types

### class `CaveType`

```java
public class CaveType
```

#### Fields

- `Int2FlagsCondition biomeMask`  
  _final_
- `BlockFluidEntry blockEntry`  
  _final_
- `BlockMaskCondition blockMask`  
  _final_
- `IFloatRange depth`  
  _final_
- `FluidLevel EMPTY`  
  _final_
- `CaveNodeType entryNodeType`  
  _final_
- `int environment`  
  _final_
- `IDoubleRange fixedEntryHeight`  
  _final_
- `NoiseProperty fixedEntryHeightNoise`  
  _final_
- `FluidLevel fluidLevel`  
  _final_
- `int hashCode`  
  _final_
- `int height`  
  _final_
- `ICoordinateCondition heightCondition`  
  _final_
- `IHeightThresholdInterpreter heightFactors`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `double maximumSize`  
  _final_
- `String name`  
  _final_
- `IFloatRange pitch`  
  _final_
- `IPointGenerator pointGenerator`  
  _final_
- `int result`
- `return result`
- `boolean submerge`  
  _final_
- `boolean surfaceLimited`  
  _final_
- `double val`
- `return y`
- `IFloatRange yaw`  
  _final_

#### Methods / Constructors

- **ctor** `_hashCode()`
- **method** `int _hashCode()`  
  _private_
- **method** `public CaveType(String name, CaveNodeType entryNodeType, IFloatRange yaw, IFloatRange pitch, IFloatRange depth, IHeightThresholdInterpreter heightFactors, IPointGenerator pointGenerator, Int2FlagsCondition biomeMask, BlockMaskCondition blockMask, ICoordinateCondition mapCondition, ICoordinateCondition heightCondition, IDoubleRange fixedEntryHeight, NoiseProperty fixedEntryHeightNoise, FluidLevel fluidLevel, int environment, boolean surfaceLimited, boolean submerge, double maximumSize)`
- **ctor** `eval(seed, x, z)`
- **ctor** `eval(seed, x, y, z)`
- **ctor** `floor(val)`
- **method** `public FluidLevel(BlockFluidEntry blockEntry, int height)`
- **method** `Int2FlagsCondition getBiomeMask()`  
  _public_
- **method** `BlockFluidEntry getBlockEntry()`  
  _public_
- **method** `BlockMaskCondition getBlockMask()`  
  _public_
- **method** `CaveNodeType getEntryNode()`  
  _public_
- **method** `IPointGenerator getEntryPointGenerator()`  
  _public_
- **method** `int getEnvironment()`  
  _public_
- **method** `FluidLevel getFluidLevel()`  
  _public_
- **method** `int getHeight()`  
  _public_
- **method** `ICoordinateCondition getHeightCondition()`  
  _public_
- **method** `float getHeightRadiusFactor(int seed, double x, double z, int y)`  
  _public_
- **method** `double getMaximumSize()`  
  _public_
- **method** `int getModifiedStartHeight(int seed, int x, int y, int z, Random random)`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `int getStartDepth(Random random)`  
  _public_
- **method** `float getStartPitch(Random random)`  
  _public_
- **method** `float getStartYaw(Random random)`  
  _public_
- **ctor** `getThreshold(seed, x, z, y)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.fixedEntryHeightNoise != null)`
- **method** `boolean isEntryThreshold(int seed, int x, int z)`  
  _public_
- **method** `boolean isHeightThreshold(int seed, int x, int y, int z)`  
  _public_
- **method** `boolean isSubmerge()`  
  _public_
- **method** `boolean isSurfaceLimited()`  
  _public_
- **method** `String toString()`  
  _public_

### class `FluidLevel`

```java
static class FluidLevel
```

#### Fields

- `BlockFluidEntry blockEntry`  
  _final_
- `FluidLevel EMPTY`  
  _final_
- `int height`  
  _final_

#### Methods / Constructors

- **method** `public FluidLevel(BlockFluidEntry blockEntry, int height)`
- **method** `BlockFluidEntry getBlockEntry()`  
  _public_
- **method** `int getHeight()`  
  _public_

