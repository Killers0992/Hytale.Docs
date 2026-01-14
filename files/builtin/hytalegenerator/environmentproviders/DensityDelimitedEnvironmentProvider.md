# builtin/hytalegenerator/environmentproviders/DensityDelimitedEnvironmentProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/environmentproviders/DensityDelimitedEnvironmentProvider.java`

## Types

### class `DensityDelimitedEnvironmentProvider`

```java
public class DensityDelimitedEnvironmentProvider extends EnvironmentProvider /* */
```

#### Fields

- `List<DelimiterDouble<EnvironmentProvider>> delimiters`  
  _final_
- `Density density`  
  _final_
- `double densityValue`
- `RangeDouble range`

#### Methods / Constructors

- **ctor** `add(delimiter)`
- **method** `public DensityDelimitedEnvironmentProvider(@Nonnull List<DelimiterDouble<EnvironmentProvider>> delimiters, @Nonnull Density density)`
- **ctor** `for(DelimiterDouble<EnvironmentProvider> delimiter : delimiters)`
- **ctor** `for(DelimiterDouble<EnvironmentProvider> delimiter : this.delimiters)`
- **ctor** `getRange()`
- **method** `int getValue(@Nonnull EnvironmentProvider.Context context)`  
  _public_
- **ctor** `getValue(context)`

