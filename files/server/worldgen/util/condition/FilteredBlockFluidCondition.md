# server/worldgen/util/condition/FilteredBlockFluidCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/condition/FilteredBlockFluidCondition.java`

## Types

### class `FilteredBlockFluidCondition`

```java
public class FilteredBlockFluidCondition implements IBlockFluidCondition /* */
```

#### Fields

- `IBlockFluidCondition condition`  
  _final_
- `return false`
- `IBlockFluidCondition filter`  
  _final_

#### Methods / Constructors

- **method** `boolean eval(int block, int fluid)`  
  _public_
- **ctor** `eval(block, fluid)`
- **method** `public FilteredBlockFluidCondition(int blockId, IBlockFluidCondition condition)`
- **method** `public FilteredBlockFluidCondition(IBlockFluidCondition filter, IBlockFluidCondition condition)`
- **method** `String toString()`  
  _public_

