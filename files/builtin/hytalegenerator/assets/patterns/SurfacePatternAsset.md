# builtin/hytalegenerator/assets/patterns/SurfacePatternAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/patterns/SurfacePatternAsset.java`

## Types

### class `SurfacePatternAsset`

```java
public class SurfacePatternAsset extends PatternAsset /* */
```

#### Fields

- `BuilderCodec<SurfacePatternAsset> CODEC`  
  _final_
- `SurfacePattern.Facing[] facings`  
  _private_
- `Pattern floorPattern`
- `PatternAsset origin`  
  _private_
- `int originGap`  
  _private_
- `Pattern originPattern`
- `double originRadius`  
  _private_
- `SurfacePattern pattern`
- `ArrayList<Pattern> patterns`
- `boolean requireAllFacings`  
  _private_
- `PatternAsset surface`  
  _private_
- `int surfaceGap`  
  _private_
- `double surfaceRadius`  
  _private_

#### Methods / Constructors

- **ctor** `add(pattern)`
- **method** `new AndPattern(patterns)`
- **ctor** `build()`
- **method** `Pattern build(@Nonnull PatternAsset.Argument argument)`  
  _public_
- **ctor** `build(argument)`
- **ctor** `build(argument)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **method** `new ConstantPatternAsset()`
- **method** `new ConstantPatternAsset()`
- **ctor** `for(SurfacePattern.Facing s : this.facings)`
- **ctor** `if(this.requireAllFacings)`
- **ctor** `noPattern()`
- **method** `new OrPattern(patterns)`
- **method** `new SurfacePattern(floorPattern, originPattern, this.surfaceRadius, this.originRadius, s, this.surfaceGap, this.originGap)`

