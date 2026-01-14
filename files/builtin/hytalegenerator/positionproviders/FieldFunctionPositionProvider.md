# builtin/hytalegenerator/positionproviders/FieldFunctionPositionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/positionproviders/FieldFunctionPositionProvider.java`

## Types

### class `FieldFunctionPositionProvider`

```java
public class FieldFunctionPositionProvider extends PositionProvider
```

#### Fields

- `PositionProvider.Context childContext`
- `Delimiter d`
- `List<Delimiter> delimiters`  
  _final_
- `Density.Context densityContext`
- `Density field`  
  _final_
- `double max`
- `double min`
- `PositionProvider positionProvider`  
  _final_
- `double value`

#### Methods / Constructors

- **ctor** `accept(p)`
- **ctor** `add(d)`
- **method** `void addDelimiter(double min, double max)`  
  _public_
- **ctor** `Context(context)`
- **ctor** `Context()`
- **method** `new Delimiter()`
- **method** `public FieldFunctionPositionProvider(@Nonnull Density field, @Nonnull PositionProvider positionProvider)`
- **ctor** `for(Delimiter d : this.delimiters)`
- **method** `boolean isInside(double v)`
- **method** `void positionsIn(@Nonnull PositionProvider.Context context)`  
  _public_
- **ctor** `positionsIn(childContext)`
- **ctor** `process(densityContext)`
- **ctor** `return(v >= this.min && v < this.max)`

### class `Delimiter`

```java
static class Delimiter
```

#### Fields

- `double max`
- `double min`

#### Methods / Constructors

- **method** `boolean isInside(double v)`
- **ctor** `return(v >= this.min && v < this.max)`

