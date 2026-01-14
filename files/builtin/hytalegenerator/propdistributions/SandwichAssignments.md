# builtin/hytalegenerator/propdistributions/SandwichAssignments.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/propdistributions/SandwichAssignments.java`

## Types

### class `SandwichAssignments`

```java
public class SandwichAssignments extends Assignments /* */
```

#### Fields

- `Assignments assignments`
- `ArrayList<Prop> list`
- `return list`
- `double maxY`
- `double minY`
- `int runtime`  
  _final_
- `List<VerticalDelimiter> verticalDelimiters`  
  _final_

#### Methods / Constructors

- **ctor** `for(VerticalDelimiter fd : this.verticalDelimiters)`
- **ctor** `for(VerticalDelimiter f : this.verticalDelimiters)`
- **method** `List<Prop> getAllPossibleProps()`  
  _public_
- **method** `int getRuntime()`  
  _public_
- **method** `boolean isInside(double fieldValue)`
- **ctor** `noProp()`
- **ctor** `noProp()`
- **method** `Prop propAt(@Nonnull Vector3d position, @Nonnull WorkerIndexer.Id id, double distanceTOBiomeEdge)`  
  _public_
- **ctor** `propAt(position, id, distanceTOBiomeEdge)`
- **ctor** `return(fieldValue < this.maxY && fieldValue >= this.minY)`
- **method** `public SandwichAssignments(@Nonnull List<VerticalDelimiter> verticalDelimiters, int runtime)`
- **method** `public VerticalDelimiter(@Nonnull Assignments propDistributions, double minY, double maxY)`

### class `VerticalDelimiter`

```java
static class VerticalDelimiter
```

#### Fields

- `Assignments assignments`
- `double maxY`
- `double minY`

#### Methods / Constructors

- **method** `boolean isInside(double fieldValue)`
- **ctor** `return(fieldValue < this.maxY && fieldValue >= this.minY)`
- **method** `public VerticalDelimiter(@Nonnull Assignments propDistributions, double minY, double maxY)`

