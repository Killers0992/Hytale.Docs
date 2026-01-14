# builtin/hytalegenerator/propdistributions/FieldFunctionAssignments.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/propdistributions/FieldFunctionAssignments.java`

## Types

### class `FieldFunctionAssignments`

```java
public class FieldFunctionAssignments extends Assignments /* */
```

#### Fields

- `Assignments assignments`
- `double bottom`
- `Density.Context context`
- `Density density`  
  _final_
- `List<FieldDelimiter> fieldDelimiters`  
  _final_
- `double fieldValue`
- `ArrayList<Prop> list`
- `return list`
- `int runtime`  
  _final_
- `double top`

#### Methods / Constructors

- **ctor** `Context()`
- **method** `public FieldDelimiter(@Nonnull Assignments propDistributions, double bottom, double top)`
- **method** `public FieldFunctionAssignments(@Nonnull Density functionTree, @Nonnull List<FieldDelimiter> fieldDelimiters, int runtime)`
- **ctor** `for(FieldDelimiter fd : this.fieldDelimiters)`
- **ctor** `for(FieldDelimiter f : this.fieldDelimiters)`
- **method** `List<Prop> getAllPossibleProps()`  
  _public_
- **method** `int getRuntime()`  
  _public_
- **method** `boolean isInside(double fieldValue)`
- **ctor** `noProp()`
- **ctor** `noProp()`
- **ctor** `process(context)`
- **method** `Prop propAt(@Nonnull Vector3d position, @Nonnull WorkerIndexer.Id id, double distanceTOBiomeEdge)`  
  _public_
- **ctor** `propAt(position, id, distanceTOBiomeEdge)`
- **ctor** `return(fieldValue < this.top && fieldValue >= this.bottom)`

### class `FieldDelimiter`

```java
static class FieldDelimiter
```

#### Fields

- `Assignments assignments`
- `double bottom`
- `double top`

#### Methods / Constructors

- **method** `public FieldDelimiter(@Nonnull Assignments propDistributions, double bottom, double top)`
- **method** `boolean isInside(double fieldValue)`
- **ctor** `return(fieldValue < this.top && fieldValue >= this.bottom)`

