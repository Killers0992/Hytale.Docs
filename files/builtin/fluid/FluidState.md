# builtin/fluid/FluidState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/fluid/FluidState.java`

## Types

### class `FluidState`

```java
final class FluidState extends Record
```

#### Fields

- `FluidState[] FLUID_STATES`  
  _final_
- `int fluidLevel`  
  _final_
- `int FULL_LEVEL`  
  _final_
- `int i`
- `ObjectArrayList<FluidState> objectArrayList`
- `int SOURCE_LEVEL`  
  _static_
- `byte verticalFill`  
  _final_

#### Methods / Constructors

- **method** `boolean equals(Object o)`  
  _final_
- **method** `int fluidLevel()`  
  _public_
- **method** `public FluidState(int fluidLevel, byte verticalFill)`
- **method** `public FluidState(int fluidLevel, int verticalFill)`
- **ctor** `for(int i = 1; i <= maxLevel; i++)`
- **ctor** `generateFluidStates(8)`
- **method** `FluidState[] generateFluidStates(int maxLevel)`  
  _static_
- **method** `int hashCode()`  
  _final_
- **method** `new ObjectArrayList()`
- **ctor** `toArray(x$0 -> new FluidState[x$0])`
- **method** `String toString()`  
  _public_
- **method** `byte verticalFill()`  
  _public_

