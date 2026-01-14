# builtin/hytalegenerator/density/nodes/MixDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/MixDensity.java`

## Types

### class `MixDensity`

```java
public class MixDensity extends Density
```

#### Fields

- `Density densityA`  
  _private_
- `Density densityB`  
  _private_
- `double influence`
- `Density influenceDensity`  
  _private_
- `double mixedValue`
- `return mixedValue`
- `double THRESHOLD_INPUT_A`
- `double THRESHOLD_INPUT_B`
- `double valueA`
- `double valueB`

#### Methods / Constructors

- **ctor** `if(influence <= 0.0D)`
- **ctor** `if(influence >= 1.0D)`
- **ctor** `if(inputs.length != 3)`
- **method** `new IllegalArgumentException("inputs.length != 3")`
- **method** `public MixDensity(@Nonnull Density densityA, @Nonnull Density densityB, @Nonnull Density influenceDensity)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **ctor** `process(context)`
- **ctor** `process(context)`
- **ctor** `process(context)`
- **ctor** `process(context)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_

