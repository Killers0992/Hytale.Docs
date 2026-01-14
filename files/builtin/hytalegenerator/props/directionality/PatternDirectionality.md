# builtin/hytalegenerator/props/directionality/PatternDirectionality.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/props/directionality/PatternDirectionality.java`

## Types

### class `PatternDirectionality`

```java
public class PatternDirectionality extends Directionality /* */
```

#### Fields

- `PrefabRotation east`  
  _final_
- `Pattern eastPattern`  
  _final_
- `Pattern generalPattern`  
  _final_
- `PrefabRotation north`  
  _final_
- `Pattern northPattern`  
  _final_
- `return null`
- `FastRandom random`
- `List<PrefabRotation> rotations`  
  _final_
- `SeedGenerator seedGenerator`  
  _final_
- `PrefabRotation south`  
  _final_
- `Pattern southPattern`  
  _final_
- `ArrayList<PrefabRotation> successful`
- `PrefabRotation west`  
  _final_
- `Pattern westPattern`  
  _final_

#### Methods / Constructors

- **ctor** `add(this.north)`
- **ctor** `add(this.south)`
- **ctor** `add(this.east)`
- **ctor** `add(this.west)`
- **method** `Pattern getGeneralPattern()`  
  _public_
- **method** `List<PrefabRotation> getPossibleRotations()`  
  _public_
- **ctor** `getRange()`
- **method** `Vector3i getReadRangeWith(@Nonnull Scanner scanner)`  
  _public_
- **method** `PrefabRotation getRotationAt(@Nonnull Pattern.Context context)`  
  _public_
- **method** `public PatternDirectionality(@Nonnull OrthogonalDirection startingDirection, @Nonnull Pattern southPattern, @Nonnull Pattern northPattern, @Nonnull Pattern eastPattern, @Nonnull Pattern westPattern, int seed)`
- **method** `new SeedGenerator(seed)`
- **ctor** `switch(startingDirection)`

