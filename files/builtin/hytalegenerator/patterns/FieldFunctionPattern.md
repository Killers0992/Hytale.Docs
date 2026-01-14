# builtin/hytalegenerator/patterns/FieldFunctionPattern.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/patterns/FieldFunctionPattern.java`

## Types

### class `FieldFunctionPattern`

```java
public class FieldFunctionPattern extends Pattern
```

#### Fields

- `Delimiter d`
- `List<Delimiter> delimiters`  
  _final_
- `double density`
- `Density.Context densityContext`
- `return false`
- `Density field`  
  _final_
- `double max`
- `double min`
- `SpaceSize readSpaceSize`  
  _final_
- `return true`

#### Methods / Constructors

- **ctor** `add(d)`
- **method** `void addDelimiter(double min, double max)`  
  _public_
- **ctor** `clone()`
- **ctor** `Context(context)`
- **method** `new Delimiter()`
- **ctor** `empty()`
- **method** `public FieldFunctionPattern(@Nonnull Density field)`
- **ctor** `for(Delimiter d : this.delimiters)`
- **method** `boolean isInside(double v)`
- **method** `boolean matches(@Nonnull Pattern.Context context)`  
  _public_
- **ctor** `process(densityContext)`
- **method** `SpaceSize readSpace()`  
  _public_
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

