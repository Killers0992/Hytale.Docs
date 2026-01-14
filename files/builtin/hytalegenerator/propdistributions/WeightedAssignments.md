# builtin/hytalegenerator/propdistributions/WeightedAssignments.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/propdistributions/WeightedAssignments.java`

## Types

### class `WeightedAssignments`

```java
public class WeightedAssignments extends Assignments /* */
```

#### Fields

- `ArrayList<Prop> list`
- `return list`
- `double noneProbability`  
  _final_
- `FastRandom rand`
- `int runtime`  
  _final_
- `SeedGenerator seedGenerator`  
  _final_
- `WeightedMap<Assignments> weightedDistributions`  
  _final_
- `long x`
- `long y`
- `long z`

#### Methods / Constructors

- **method** `List<Prop> getAllPossibleProps()`  
  _public_
- **method** `int getRuntime()`  
  _public_
- **ctor** `noProp()`
- **ctor** `noProp()`
- **method** `Prop propAt(@Nonnull Vector3d position, @Nonnull WorkerIndexer.Id id, double distanceTOBiomeEdge)`  
  _public_
- **ctor** `propAt(position, id, distanceTOBiomeEdge)`
- **method** `new SeedGenerator(seed)`
- **method** `public WeightedAssignments(@Nonnull WeightedMap<Assignments> props, int seed, double noneProbability, int runtime)`
- **method** `new WeightedMap(props)`

