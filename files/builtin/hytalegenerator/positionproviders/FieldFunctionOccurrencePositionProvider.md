# builtin/hytalegenerator/positionproviders/FieldFunctionOccurrencePositionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/positionproviders/FieldFunctionOccurrencePositionProvider.java`

## Types

### class `FieldFunctionOccurrencePositionProvider`

```java
public class FieldFunctionOccurrencePositionProvider extends PositionProvider /* */
```

#### Fields

- `PositionProvider.Context childContext`
- `Density.Context densityContext`
- `double discardChance`
- `Density field`  
  _final_
- `double FP_RESOLUTION`  
  _final_
- `PositionProvider positionProvider`  
  _final_
- `FastRandom random`
- `SeedGenerator seedGenerator`  
  _final_

#### Methods / Constructors

- **ctor** `accept(position)`
- **ctor** `Context(context)`
- **ctor** `Context()`
- **method** `public FieldFunctionOccurrencePositionProvider(@Nonnull Density field, @Nonnull PositionProvider positionProvider, int seed)`
- **method** `void positionsIn(@Nonnull PositionProvider.Context context)`  
  _public_
- **ctor** `positionsIn(childContext)`
- **ctor** `process(densityContext)`
- **method** `new SeedGenerator(seed)`

