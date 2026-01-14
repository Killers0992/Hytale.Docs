# builtin/hytalegenerator/materialproviders/FieldFunctionMaterialProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/FieldFunctionMaterialProvider.java`

## Types

### class `FieldFunctionMaterialProvider`

```java
public class FieldFunctionMaterialProvider extends MaterialProvider<V> /* */
```

#### Fields

- `double bottom`
- `Density.Context childContext`
- `Density density`  
  _final_
- `double densityValue`
- `FieldDelimiter<V>[] fieldDelimiters`  
  _final_
- `int i`
- `MaterialProvider<V> materialProvider`
- `return null`
- `double top`

#### Methods / Constructors

- **ctor** `Context(context)`
- **method** `public FieldDelimiter(@Nonnull MaterialProvider<V> materialProvider, double bottom, double top)`
- **method** `public FieldFunctionMaterialProvider(@Nonnull Density density, @Nonnull List<FieldDelimiter<V>> delimiters)`
- **ctor** `for(FieldDelimiter<V> field : delimiters)`
- **ctor** `for(int i = 0; i < delimiters.size()`
- **ctor** `for(FieldDelimiter<V> delimiter : this.fieldDelimiters)`
- **ctor** `get(i)`
- **method** `V getVoxelTypeAt(@Nonnull MaterialProvider.Context context)`  
  _public_
- **ctor** `getVoxelTypeAt(context)`
- **method** `new IllegalArgumentException("delimiters contain null value")`
- **method** `boolean isInside(double fieldValue)`
- **ctor** `process(childContext)`
- **ctor** `return(fieldValue < this.top && fieldValue >= this.bottom)`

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

