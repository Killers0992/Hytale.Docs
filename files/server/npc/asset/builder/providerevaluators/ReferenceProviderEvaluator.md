# server/npc/asset/builder/providerevaluators/ReferenceProviderEvaluator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/providerevaluators/ReferenceProviderEvaluator.java`

## Types

### class `ReferenceProviderEvaluator`

```java
public class ReferenceProviderEvaluator implements FeatureProviderEvaluator, ParameterProviderEvaluator /* */
```

#### Fields

- `Class<?> classType`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `Builder<Object> referencedBuilder`
- `int referenceIndex`  
  _final_
- `FeatureEvaluatorHelper resolvedProviderSet`  
  _private_
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `getCachedBuilder(this.referenceIndex, this.classType)`
- **ctor** `getEvaluatorHelper()`
- **method** `boolean hasParameter(String parameter, ParameterType type)`  
  _public_
- **method** `boolean provides(EnumSet<Feature> feature)`  
  _public_
- **method** `public ReferenceProviderEvaluator(int referenceIndex, Class<?> classType)`
- **method** `void resolveReferences(@Nonnull BuilderManager manager)`  
  _public_

