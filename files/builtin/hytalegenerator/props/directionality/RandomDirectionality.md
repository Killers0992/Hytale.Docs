# builtin/hytalegenerator/props/directionality/RandomDirectionality.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/props/directionality/RandomDirectionality.java`

## Types

### class `RandomDirectionality`

```java
public class RandomDirectionality extends Directionality /* */
```

#### Fields

- `Pattern pattern`  
  _final_
- `FastRandom random`
- `List<PrefabRotation> rotations`  
  _final_
- `SeedGenerator seedGenerator`  
  _final_

#### Methods / Constructors

- **method** `Pattern getGeneralPattern()`  
  _public_
- **method** `List<PrefabRotation> getPossibleRotations()`  
  _public_
- **ctor** `getRange()`
- **method** `Vector3i getReadRangeWith(@Nonnull Scanner scanner)`  
  _public_
- **method** `PrefabRotation getRotationAt(@Nonnull Pattern.Context context)`  
  _public_
- **method** `public RandomDirectionality(@Nonnull Pattern pattern, int seed)`
- **method** `new SeedGenerator(seed)`

