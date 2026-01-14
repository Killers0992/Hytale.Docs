# server/npc/asset/builder/providerevaluators/ProviderEvaluatorTypeRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/providerevaluators/ProviderEvaluatorTypeRegistry.java`

## Types

### class `ProviderEvaluatorTypeRegistry`

```java
public class ProviderEvaluatorTypeRegistry
```

#### Fields

- `SubTypeTypeAdapterFactory factory`
- `return gsonBuilder`

#### Methods / Constructors

- **ctor** `of(ProviderEvaluator.class, "Type")`
- **ctor** `registerSubType(UnconditionalFeatureProviderEvaluator.class, "ProvidesFeatureUnconditionally")`
- **ctor** `registerSubType(UnconditionalParameterProviderEvaluator.class, "ProvidesParameterUnconditionally")`
- **method** `GsonBuilder registerTypes(@Nonnull GsonBuilder gsonBuilder)`  
  _static_

