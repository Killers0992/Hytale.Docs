# server/npc/asset/builder/Builder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/Builder.java`

## Types

### interface `Builder`

```java
public interface Builder extends BuilderContext, SchemaConvertable<Void>, NamedSchema /* */
```

#### Fields

- `return false`
- `return false`
- `return null`

#### Methods / Constructors

- **method** `void addDynamicDependency(int builderIndex)`  
  _default_
- **method** `T build(BuilderSupport paramBuilderSupport)`
- **method** `boolean canRequireFeature()`
- **method** `Class<T> category()`
- **method** `void clearDynamicDependencies()`  
  _default_
- **method** `boolean excludeFromRegularBuilding()`
- **method** `BuilderDescriptorState getBuilderDescriptorState()`
- **method** `BuilderParameters getBuilderParameters()`
- **method** `IntSet getDependencies()`
- **method** `BuilderDescriptor getDescriptor(String paramString1, String paramString2, BuilderManager paramBuilderManager)`
- **method** `IntSet getDynamicDependencies()`  
  _default_
- **method** `FeatureEvaluatorHelper getEvaluatorHelper()`
- **method** `InstructionContextHelper getInstructionContextHelper()`
- **method** `StateMappingHelper getStateMappingHelper()`
- **method** `String getTypeName()`
- **method** `boolean hasDynamicDependencies()`  
  _default_
- **method** `void ignoreAttribute(String paramString)`
- **method** `new IllegalStateException("Builder: Adding dynamic dependencies is not supported")`
- **method** `boolean isDeprecated()`  
  _default_
- **method** `boolean isEnabled(ExecutionContext paramExecutionContext)`
- **method** `boolean isSpawnable()`  
  _default_
- **method** `void readConfig(BuilderContext paramBuilderContext, JsonElement paramJsonElement, BuilderManager paramBuilderManager, BuilderParameters paramBuilderParameters, BuilderValidationHelper paramBuilderValidationHelper)`
- **method** `void setLabel(String paramString)`
- **method** `void setTypeName(String paramString)`
- **method** `Schema toSchema(@Nonnull SchemaContext paramSchemaContext)`
- **method** `boolean validate(String paramString, NPCLoadTimeValidationHelper paramNPCLoadTimeValidationHelper, ExecutionContext paramExecutionContext, Scope paramScope, List<String> paramList)`
- **method** `void validateReferencedProvidedFeatures(BuilderManager paramBuilderManager, ExecutionContext paramExecutionContext)`

