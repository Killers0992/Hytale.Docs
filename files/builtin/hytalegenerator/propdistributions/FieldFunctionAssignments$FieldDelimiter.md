# builtin/hytalegenerator/propdistributions/FieldFunctionAssignments$FieldDelimiter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/propdistributions/FieldFunctionAssignments$FieldDelimiter.java`

## Types

### class `FieldDelimiter`

```java
public class FieldDelimiter
```

#### Fields

- `Assignments assignments`
- `double bottom`
- `double top`

#### Methods / Constructors

- **method** `public FieldDelimiter(@Nonnull Assignments propDistributions, double bottom, double top)`
- **method** `boolean isInside(double fieldValue)`
- **ctor** `return(fieldValue < this.top && fieldValue >= this.bottom)`

