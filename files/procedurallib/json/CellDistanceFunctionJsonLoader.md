# procedurallib/json/CellDistanceFunctionJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/CellDistanceFunctionJsonLoader.java`

## Types

### class `CellDistanceFunctionJsonLoader`

```java
public class CellDistanceFunctionJsonLoader extends SeedResource>
```

#### Fields

- `CellType cellType`
- `return cellType`
- `CellDistanceFunction distanceFunction`
- `MeasurementMode measurementMode`  
  _final_
- `PointDistanceFunction pointDistanceFunction`  
  _final_

#### Methods / Constructors

- **method** `public CellDistanceFunctionJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, @Nullable PointDistanceFunction pointDistanceFunction)`
- **method** `public CellDistanceFunctionJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json, MeasurementMode measurementMode, @Nullable PointDistanceFunction pointDistanceFunction)`
- **method** `CellDistanceFunction load()`  
  _public_
- **ctor** `load()`
- **method** `CellType loadCellType()`  
  _protected_
- **ctor** `loadDistanceFunction()`
- **method** `CellDistanceFunction loadDistanceFunction()`  
  _protected_
- **method** `new MatchException(null, null)`
- **method** `new MatchException(null, null)`
- **ctor** `switch(this.measurementMode)`
- **ctor** `this(seed, dataFolder, json, MeasurementMode.CENTRE_DISTANCE, pointDistanceFunction)`

