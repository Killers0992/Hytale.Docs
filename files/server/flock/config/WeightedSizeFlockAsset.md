# server/flock/config/WeightedSizeFlockAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/config/WeightedSizeFlockAsset.java`

## Types

### class `WeightedSizeFlockAsset`

```java
public class WeightedSizeFlockAsset extends FlockAsset /* */
```

#### Fields

- `BuilderCodec<WeightedSizeFlockAsset> CODEC`  
  _final_
- `int index`
- `int minSize`  
  _protected_
- `double[] sizeWeights`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `int getMinFlockSize()`  
  _public_
- **method** `int getMinSize()`  
  _public_
- **method** `double[] getSizeWeights()`  
  _public_
- **method** `int pickFlockSize()`  
  _public_
- **ctor** `pickWeightedIndex(this.sizeWeights)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

