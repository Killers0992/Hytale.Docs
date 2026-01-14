# builtin/hytalegenerator/materialproviders/TerrainDensityMaterialProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/TerrainDensityMaterialProvider.java`

## Types

### class `TerrainDensityMaterialProvider`

```java
public class TerrainDensityMaterialProvider extends MaterialProvider<V>
```

#### Fields

- `double bottom`
- `FieldDelimiter<V>[] fieldDelimiters`  
  _final_
- `int i`
- `MaterialProvider<V> materialProvider`
- `return null`
- `double top`

#### Methods / Constructors

- **method** `public FieldDelimiter(@Nonnull MaterialProvider<V> materialProvider, double bottom, double top)`
- **ctor** `for(FieldDelimiter<V> field : delimiters)`
- **ctor** `for(int i = 0; i < delimiters.size()`
- **ctor** `for(FieldDelimiter<V> delimiter : this.fieldDelimiters)`
- **ctor** `get(i)`
- **method** `V getVoxelTypeAt(@Nonnull MaterialProvider.Context context)`  
  _public_
- **ctor** `getVoxelTypeAt(context)`
- **method** `new IllegalArgumentException("delimiters contain null value")`
- **method** `boolean isInside(double fieldValue)`
- **ctor** `return(fieldValue < this.top && fieldValue >= this.bottom)`
- **method** `public TerrainDensityMaterialProvider(@Nonnull List<FieldDelimiter<V>> delimiters)`

### class `FieldDelimiter`

```java
static class FieldDelimiter
```

#### Fields

- `double bottom`
- `MaterialProvider<V> materialProvider`
- `double top`

#### Methods / Constructors

- **method** `public FieldDelimiter(@Nonnull MaterialProvider<V> materialProvider, double bottom, double top)`
- **method** `boolean isInside(double fieldValue)`
- **ctor** `return(fieldValue < this.top && fieldValue >= this.bottom)`

