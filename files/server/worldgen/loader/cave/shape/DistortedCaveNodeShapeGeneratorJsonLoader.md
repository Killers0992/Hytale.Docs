# server/worldgen/loader/cave/shape/DistortedCaveNodeShapeGeneratorJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/shape/DistortedCaveNodeShapeGeneratorJsonLoader.java`

## Types

### class `DistortedCaveNodeShapeGeneratorJsonLoader`

```java
public class DistortedCaveNodeShapeGeneratorJsonLoader extends CaveNodeShapeGeneratorJsonLoader
```

#### Fields

- `GeneralNoise.InterpolationFunction DEFAULT_INTERPOLATION`  
  _final_
- `DistortedShape.Factory DEFAULT_SHAPE`  
  _final_
- `ShapeDistortion distortion`
- `return distortion`
- `boolean inherit`
- `return inherit`
- `GeneralNoise.InterpolationFunction interpolation`
- `return interpolation`
- `String KEY_DISTORTION`  
  _final_
- `String KEY_HEIGHT`  
  _final_
- `String KEY_INHERIT_PARENT_RADIUS`  
  _final_
- `String KEY_INTERPOLATION`  
  _final_
- `String KEY_LENGTH`  
  _final_
- `String KEY_MID_HEIGHT`  
  _final_
- `String KEY_MID_WIDTH`  
  _final_
- `String KEY_RADIUS_X`  
  _final_
- `String KEY_RADIUS_Y`  
  _final_
- `String KEY_RADIUS_Z`  
  _final_
- `String KEY_SHAPE`  
  _final_
- `String KEY_WIDTH`  
  _final_
- `IDoubleRange length`
- `return length`
- `IDoubleRange midHeight`
- `return midHeight`
- `IDoubleRange midWidth`
- `return midWidth`
- `DistortedShape.Factory shape`
- `return shape`

#### Methods / Constructors

- **method** `public DistortedCaveNodeShapeGeneratorJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `getAsBoolean()`
- **ctor** `getDefault()`
- **ctor** `if(shape != null)`
- **method** `CaveNodeShapeEnum.CaveNodeShapeGenerator load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `IDoubleRange loadHeight()`  
  _private_
- **method** `boolean loadInheritParentRadius()`  
  _private_
- **method** `GeneralNoise.InterpolationFunction loadInterpolation()`  
  _private_
- **method** `IDoubleRange loadLength()`  
  _private_
- **method** `IDoubleRange loadMidHeight()`  
  _private_
- **method** `IDoubleRange loadMidWidth()`  
  _private_
- **method** `DistortedShape.Factory loadShape()`  
  _private_
- **method** `ShapeDistortion loadShapeDistortion()`  
  _private_
- **method** `IDoubleRange loadWidth()`  
  _private_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `GeneralNoise.InterpolationFunction DEFAULT_INTERPOLATION`  
  _final_
- `DistortedShape.Factory DEFAULT_SHAPE`  
  _final_
- `String KEY_DISTORTION`  
  _final_
- `String KEY_HEIGHT`  
  _final_
- `String KEY_INHERIT_PARENT_RADIUS`  
  _final_
- `String KEY_INTERPOLATION`  
  _final_
- `String KEY_LENGTH`  
  _final_
- `String KEY_MID_HEIGHT`  
  _final_
- `String KEY_MID_WIDTH`  
  _final_
- `String KEY_RADIUS_X`  
  _final_
- `String KEY_RADIUS_Y`  
  _final_
- `String KEY_RADIUS_Z`  
  _final_
- `String KEY_SHAPE`  
  _final_
- `String KEY_WIDTH`  
  _final_

#### Methods / Constructors

- **ctor** `getDefault()`

