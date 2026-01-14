# builtin/hytalegenerator/materialproviders/TerrainDensityMaterialProvider$FieldDelimiter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/TerrainDensityMaterialProvider$FieldDelimiter.java`

## Types

### class `FieldDelimiter`

```java
public class FieldDelimiter
```

#### Fields

- `double bottom`
- `MaterialProvider<V> materialProvider`
- `double top`

#### Methods / Constructors

- **method** `public FieldDelimiter(@Nonnull MaterialProvider<V> materialProvider, double bottom, double top)`
- **method** `boolean isInside(double fieldValue)`
- **ctor** `return(fieldValue < this.top && fieldValue >= this.bottom)`

