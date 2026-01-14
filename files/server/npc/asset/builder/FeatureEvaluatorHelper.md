# server/npc/asset/builder/FeatureEvaluatorHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/FeatureEvaluatorHelper.java`

## Types

### class `FeatureEvaluatorHelper`

```java
public class FeatureEvaluatorHelper
```

#### Fields

- `ExecutionContext>> componentRequirementValidators`
- `boolean containsProviderReference`  
  _private_
- `boolean disallowParameterProviders`  
  _private_
- `List<ProviderEvaluator> evaluators`  
  _private_
- `boolean isFeatureRequiringComponent`  
  _private_
- `boolean locked`  
  _private_
- `ExecutionContext>> providerReferenceValidators`
- `return this`

#### Methods / Constructors

- **ctor** `accept(manager, context)`
- **ctor** `accept(providers, context)`
- **method** `void add(ProviderEvaluator evaluator)`  
  _public_
- **ctor** `add(evaluator)`
- **ctor** `add(referenceValidator)`
- **ctor** `add(validator)`
- **method** `void addComponentRequirementValidator(BiConsumer<FeatureEvaluatorHelper, ExecutionContext> validator)`  
  _public_
- **method** `void addProviderReferenceValidator(BiConsumer<BuilderManager, ExecutionContext> referenceValidator)`  
  _public_
- **method** `boolean belongsToFeatureRequiringComponent()`  
  _public_
- **method** `boolean canAddProvider()`  
  _public_
- **method** `void disallowParameterProviders()`  
  _public_
- **method** `public FeatureEvaluatorHelper()`
- **method** `public FeatureEvaluatorHelper(boolean couldRequireFeature)`
- **ctor** `for(BiConsumer<BuilderManager, ExecutionContext> validator : this.providerReferenceValidators)`
- **ctor** `for(BiConsumer<FeatureEvaluatorHelper, ExecutionContext> validator : this.componentRequirementValidators)`
- **method** `List<ProviderEvaluator> getProviders()`  
  _public_
- **method** `boolean isDisallowParameterProviders()`  
  _public_
- **method** `FeatureEvaluatorHelper lock()`  
  _public_
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `boolean requiresProviderReferenceEvaluation()`  
  _public_
- **method** `void setContainsReference()`  
  _public_
- **ctor** `unmodifiableList(this.evaluators)`
- **method** `void validateComponentRequirements(FeatureEvaluatorHelper providers, ExecutionContext context)`  
  _public_
- **method** `void validateProviderReferences(BuilderManager manager, ExecutionContext context)`  
  _public_

