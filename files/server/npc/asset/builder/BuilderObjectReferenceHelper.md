# server/npc/asset/builder/BuilderObjectReferenceHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderObjectReferenceHelper.java`

## Types

### class `BuilderObjectReferenceHelper`

```java
public class BuilderObjectReferenceHelper extends BuilderObjectHelper<T> /* */
```

#### Fields

- `Scope additionalScope`
- `boolean bool`
- `return bool`
- `Builder<T> builder`  
  _protected_
- `Builder<T> builder`
- `Builder<T> builder`
- `Builder<T> builder`
- `return builder`
- `Builder<T> builder`
- `return builder`
- `Builder<T> builder`
- `return builder`
- `String builderInterfaceCode`
- `String[] componentInterfaces`  
  _protected_
- `ExecutionContext context`
- `JsonObject dataObj`
- `FeatureEvaluatorHelper evaluatorHelper`  
  _protected_
- `FeatureEvaluatorHelper evaluatorHelper`
- `return false`
- `return false`
- `return false`
- `return false`
- `StringHolder fileReference`  
  _final_
- `Scope globalScope`
- `boolean hasLocalComponentStates`
- `int idx`
- `T instance`
- `return instance`
- `InstructionContextHelper instructionContextHelper`
- `InternalReferenceResolver internalReferenceResolver`  
  _protected_
- `boolean isInternalReference`  
  _protected_
- `boolean isNullable`  
  _protected_
- `boolean isReference`  
  _protected_
- `JsonObject jsonObject`
- `String KEY_INTERFACE_LIST`  
  _final_
- `String KEY_LABEL`  
  _final_
- `String KEY_LOCAL`  
  _final_
- `String KEY_NULLABLE`  
  _final_
- `String KEY_REFERENCE`  
  _final_
- `String label`  
  _protected_
- `StateMappingHelper mappingHelper`
- `BuilderModifier modifier`  
  _protected_
- `Scope newScope`
- `Scope newScope`
- `return null`
- `return null`
- `return null`
- `return null`
- `String NULL_COMPONENT`  
  _final_
- `Scope oldScope`
- `Scope oldScope`
- `String reference`
- `int referenceIndex`  
  _protected_
- `JsonElement referenceValue`
- `boolean result`
- `return result`
- `T t`
- `return t`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `addDependency(this.referenceIndex)`
- **ctor** `addDynamicDependency(idx)`
- **ctor** `applyComponentStateMap(builderSupport)`
- **method** `T build(@Nonnull BuilderSupport builderSupport)`  
  _public_
- **method** `public BuilderObjectReferenceHelper(Class<?> classType, BuilderContext owner)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(IllegalArgumentException|IllegalStateException e)`
- **ctor** `createBuilder(data)`
- **method** `boolean excludeFromRegularBuild()`  
  _public_
- **ctor** `excludeFromRegularBuilding()`
- **ctor** `for(String componentInterface : this.componentInterfaces)`
- **ctor** `get(context)`
- **ctor** `getAsJsonObject()`
- **method** `Builder<T> getBuilder(@Nonnull BuilderManager builderManager, @Nonnull BuilderSupport support, boolean nullable)`  
  _public_
- **method** `Builder<T> getBuilder(@Nonnull BuilderManager builderManager, ExecutionContext context, @Nullable Builder<?> parentSpawnable)`  
  _public_
- **ctor** `getBuilder(this.referenceIndex, this.classType)`
- **ctor** `getCachedBuilder(idx, this.classType)`
- **ctor** `getExecutionContext()`
- **ctor** `getFeatureEvaluatorHelper()`
- **ctor** `getGlobalScope()`
- **ctor** `getIndex(reference)`
- **ctor** `getInstructionContextHelper()`
- **ctor** `getInterfaceCode()`
- **method** `String getLabel()`  
  _public_
- **ctor** `getStateMappingHelper()`
- **ctor** `if(hasLocalComponentStates)`
- **ctor** `if(this.modifier == null)`
- **ctor** `if(hasLocalComponentStates)`
- **ctor** `if(this.isInternalReference)`
- **ctor** `if(hasLocalComponentStates)`
- **ctor** `if(builder == null)`
- **ctor** `if(this.modifier == null)`
- **ctor** `if(this.builder != null)`
- **ctor** `if(this.isInternalReference)`
- **ctor** `if(this.referenceIndex >= 0)`
- **ctor** `if(builder == null)`
- **ctor** `if(idx >= 0)`
- **ctor** `if(referenceValue != null)`
- **ctor** `if(evaluatorHelper != null)`
- **ctor** `if(this.evaluatorHelper != null)`
- **ctor** `initialiseComponentState(builderSupport)`
- **method** `boolean isFinal()`  
  _public_
- **method** `boolean isPresent()`  
  _public_
- **ctor** `popComponentState(builderSupport)`
- **ctor** `popComponentState(builderSupport)`
- **ctor** `popComponentStateMap(builderSupport)`
- **ctor** `readBoolean(jsonObject, "Nullable", false)`
- **method** `void readConfig(@Nonnull JsonElement data, @Nonnull BuilderManager builderManager, @Nonnull BuilderParameters builderParameters, @Nonnull BuilderValidationHelper builderValidationHelper)`  
  _public_
- **method** `void readConfig(@Nonnull JsonElement data, @Nonnull BuilderFactory<T> factory, @Nonnull BuilderManager builderManager, @Nonnull BuilderParameters builderParameters, @Nonnull BuilderValidationHelper builderValidationHelper)`  
  _public_
- **ctor** `readConfig(data, builderManager, builderParameters, builderValidationHelper)`
- **ctor** `readConfig(this, data, builderManager, builderParameters, builderValidationHelper)`
- **ctor** `requireNonNull(globalScope, "Global scope should not be null when applying to an internal component")`
- **ctor** `return(this.builder != null)`
- **ctor** `setContainsReference()`
- **method** `void setFileReference(@Nonnull StringHolder holder, @Nonnull JsonObject jsonObject, @Nonnull BuilderManager builderManager)`  
  _protected_
- **method** `void setInternalReference(@Nonnull StringHolder holder, InternalReferenceResolver referenceResolver)`  
  _protected_
- **method** `void setLabel(String label)`  
  _public_
- **ctor** `setScope(newScope)`
- **ctor** `setScope(oldScope)`
- **ctor** `setScope(newScope)`
- **ctor** `setScope(oldScope)`
- **method** `new StringHolder()`
- **ctor** `super(classType, owner)`
- **ctor** `tryGetCachedValidBuilder(this.referenceIndex, this.classType)`
- **method** `boolean validate(String configName, NPCLoadTimeValidationHelper loadTimeValidationHelper, @Nonnull BuilderManager manager, @Nonnull ExecutionContext context, Scope globalScope, @Nonnull List<String> errors)`  
  _public_
- **ctor** `validate(configName, loadTimeValidationHelper, context, globalScope, errors)`
- **ctor** `validate(configName, loadTimeValidationHelper, context, globalScope, errors)`
- **ctor** `validateComponentInterfaceMatch(builderInterfaceCode)`
- **method** `void validateComponentInterfaceMatch(String builderInterfaceCode)`  
  _private_
- **ctor** `validateComponentRequirements(this.evaluatorHelper, context)`
- **ctor** `validateInstructionContext(builder, builderSupport)`
- **method** `void validateInstructionContext(@Nonnull Builder<T> builder, @Nonnull BuilderSupport support)`  
  _private_
- **ctor** `validateProviderReferences(manager, context)`
- **ctor** `validateReferencedProvidedFeatures(manager, context)`
- **ctor** `validateRequiredFeatures(builder, manager, context)`
- **ctor** `validateRequiredFeatures(builder, manager, context)`
- **method** `void validateRequiredFeatures(@Nonnull Builder<T> builder, BuilderManager manager, ExecutionContext context)`  
  _private_

