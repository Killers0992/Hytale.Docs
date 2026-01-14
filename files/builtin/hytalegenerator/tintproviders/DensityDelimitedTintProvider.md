# builtin/hytalegenerator/tintproviders/DensityDelimitedTintProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/tintproviders/DensityDelimitedTintProvider.java`

## Types

### class `DensityDelimitedTintProvider`

```java
public class DensityDelimitedTintProvider extends TintProvider /* */
```

#### Fields

- `List<DelimiterDouble<TintProvider>> delimiters`  
  _final_
- `Density density`  
  _final_
- `double densityValue`
- `RangeDouble range`

#### Methods / Constructors

- **ctor** `add(delimiter)`
- **method** `public DensityDelimitedTintProvider(@Nonnull List<DelimiterDouble<TintProvider>> delimiters, @Nonnull Density density)`
- **ctor** `for(DelimiterDouble<TintProvider> delimiter : delimiters)`
- **ctor** `for(DelimiterDouble<TintProvider> delimiter : this.delimiters)`
- **ctor** `getRange()`
- **method** `TintProvider.Result getValue(@Nonnull TintProvider.Context context)`  
  _public_
- **ctor** `getValue(context)`

