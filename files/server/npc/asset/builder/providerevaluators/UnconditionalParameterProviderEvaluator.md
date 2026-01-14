# server/npc/asset/builder/providerevaluators/UnconditionalParameterProviderEvaluator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/providerevaluators/UnconditionalParameterProviderEvaluator.java`

## Types

### class `UnconditionalParameterProviderEvaluator`

```java
public class UnconditionalParameterProviderEvaluator implements ParameterProviderEvaluator /* */
```

#### Fields

- `int i`
- `ParameterType> parameters`

#### Methods / Constructors

- **ctor** `for(int i = 0; i < parameters.length; i++)`
- **method** `boolean hasParameter(String parameter, ParameterType type)`  
  _public_
- **method** `new IllegalArgumentException("Different number of parameters to types")`
- **ctor** `put(parameters[i], types[i])`
- **method** `void resolveReferences(BuilderManager builderManager)`  
  _public_
- **method** `public UnconditionalParameterProviderEvaluator(@Nonnull String[] parameters, @Nonnull ParameterType[] types)`

