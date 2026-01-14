# builtin/hytalegenerator/assets/props/UnionPropAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/props/UnionPropAsset.java`

## Types

### class `UnionPropAsset`

```java
public class UnionPropAsset extends PropAsset /* */
```

#### Fields

- `ArrayList<Prop> chainedProps`
- `BuilderCodec<UnionPropAsset> CODEC`  
  _final_
- `PropAsset[] propAssets`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Prop build(@Nonnull PropAsset.Argument argument)`  
  _public_
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `for(PropAsset asset : this.propAssets)`
- **ctor** `noProp()`
- **method** `new UnionProp(chainedProps)`

