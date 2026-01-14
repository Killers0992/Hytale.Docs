# server/npc/asset/builder/BuilderModifier.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderModifier.java`

## Types

### class `BuilderModifier`

```java
public class BuilderModifier
```

#### Fields

- `JsonArray array`
- `ExpressionHolder> builderExpressionMap`
- `Schema childSchema`
- `String combatConfig`  
  _final_
- `String combatConfig`
- `StringSchema combatConfig`
- `JsonElement combatConfigValue`
- `ExecutionContext executionContext`
- `StatePair[] exportedStateIndexes`  
  _final_
- `BuilderExpression expression`
- `BuilderExpression expression`
- `BuilderExpression expression`  
  _final_
- `StdScope finalScope`
- `ExpressionHolder holder`
- `ExpressionHolder holder`
- `int i`
- `SchemaGenerator INSTANCE`  
  _static_
- `String> interactionVars`
- `String> interactionVars`
- `ObjectSchema interactionVars`
- `JsonElement interactionVarsValue`
- `String interfaceKey`
- `BuilderExpression> interfaceMappedExpressions`
- `JsonObject interfaceParameters`
- `JsonElement interfaceValue`
- `ExpressionHolder>> iterator`
- `String key`
- `String KEY_COMBAT_CONFIG`  
  _final_
- `String KEY_EXPORT_STATES`  
  _final_
- `String KEY_INTERACTION_VARS`  
  _final_
- `String KEY_INTERFACE_PARAMETERS`  
  _final_
- `String KEY_MODIFY`  
  _final_
- `StdScope mergedScope`
- `BuilderModifier modifier`
- `JsonObject modify`
- `JsonElement modifyObject`
- `String name`
- `Object2ObjectOpenHashMap object2ObjectOpenHashMap`
- `ObjectArrayList objectArrayList`
- `ExpressionHolder> pair`
- `JsonObject parameters`
- `Schema> props`
- `ObjectSchema s`
- `StdScope scope`
- `String state`
- `StateMappingHelper stateHelper`  
  _final_
- `String substate`
- `StateStringValidator validator`
- `ValueType valueType`

#### Methods / Constructors

- **ctor** `_processValidationResults()`
- **ctor** `accept(holder)`
- **ctor** `accept(modifier)`
- **method** `void addInterfaceMappedExpression(String interfaceKey, BuilderExpression expression)`  
  _public_
- **method** `void applyComponentStateMap(@Nonnull BuilderSupport support)`  
  _public_
- **method** `protected BuilderModifier(Object2ObjectMap<String, ExpressionHolder> builderExpressionMap, StatePair[] exportedStateIndexes, StateMappingHelper stateHelper, String combatConfig, Map<String, String> interactionVars)`
- **method** `Scope createScope(@Nonnull BuilderSupport builderSupport, @Nonnull BuilderParameters builderParameters, Scope globalScope)`  
  _public_
- **method** `return createScope(executionContext, builderParameters, globalScope)`
- **method** `Scope createScope(ExecutionContext executionContext, @Nonnull BuilderParameters builderParameters, @Nullable Scope globalScope)`  
  _public_
- **ctor** `createScope()`
- **ctor** `expectObject(modifyObject, "Modify")`
- **ctor** `expectObject(interfaceValue, "_InterfaceParameters")`
- **method** `int exportedStateCount()`  
  _public_
- **method** `public ExpressionHolder()`
- **method** `public ExpressionHolder(BuilderExpression expression)`
- **ctor** `fastIterator(this.builderExpressionMap)`
- **ctor** `for(int i = 0; i < array.size()`
- **method** `BuilderModifier fromJSON(@Nonnull JsonObject jsonObject, @Nonnull BuilderParameters builderParameters, @Nonnull StateMappingHelper helper, @Nonnull ExtraInfo extraInfo)`  
  _static_
- **ctor** `fromJSON(jsonObject, builderParameters, helper, extraInfo)`
- **ctor** `get("Modify")`
- **ctor** `get("_InterfaceParameters")`
- **ctor** `get("_CombatConfig")`
- **ctor** `get("_InteractionVars")`
- **ctor** `get(interfaceKey)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **method** `String getCombatConfig()`  
  _public_
- **ctor** `getDefaultSubState()`
- **ctor** `getExecutionContext()`
- **method** `BuilderExpression getExpression(@Nullable String interfaceKey)`  
  _public_
- **method** `String> getInteractionVars()`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **ctor** `getParameterType(name)`
- **method** `String getSchemaName()`  
  _public_
- **ctor** `getValue()`
- **method** `boolean hasInterfaceMappedExpression(String interfaceKey)`  
  _public_
- **ctor** `if(globalScope != null)`
- **ctor** `if(expression == null)`
- **ctor** `if(valueType == ValueType.VOID)`
- **ctor** `if(modifyObject != null)`
- **ctor** `if(interfaceValue != null)`
- **ctor** `if(combatConfigValue != null)`
- **ctor** `if(interactionVarsValue != null)`
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **ctor** `merge(scope)`
- **ctor** `next()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectSchema()`
- **method** `new ObjectSchema()`
- **method** `void popComponentStateMap(@Nonnull BuilderSupport support)`  
  _public_
- **ctor** `popModifiedStateMap()`
- **ctor** `put("_CombatConfig", combatConfig)`
- **ctor** `put("_InteractionVars", interactionVars)`
- **ctor** `put(interfaceKey, expression)`
- **method** `void readModifierObject(@Nonnull JsonObject jsonObject, @Nonnull BuilderParameters builderParameters, @Nonnull StringHolder holder, @Nonnull Consumer<StringHolder> referenceConsumer, @Nonnull Consumer<BuilderModifier> builderModifierConsumer, @Nonnull StateMappingHelper helper, @Nonnull ExtraInfo extraInfo)`  
  _static_
- **ctor** `refDefinition(SchemaGenerator.INSTANCE)`
- **ctor** `requireMainState()`
- **method** `new SchemaGenerator()`
- **ctor** `setAdditionalProperties(childSchema)`
- **ctor** `setModifiedStateMap(this.stateHelper, this.exportedStateIndexes)`
- **ctor** `setProperties(props)`
- **ctor** `setTitle("BuilderModifier")`
- **ctor** `setTitle("Map")`
- **method** `new StdScope(globalScope)`
- **method** `new StringSchema()`
- **ctor** `this(null)`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _static_
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_
- **ctor** `updateScope(finalScope, name, executionContext)`

### class `SchemaGenerator`

```java
static class SchemaGenerator implements SchemaConvertable<Void>, NamedSchema
```

#### Fields

- `Schema childSchema`
- `StringSchema combatConfig`
- `SchemaGenerator INSTANCE`  
  _static_
- `ObjectSchema interactionVars`
- `Schema> props`
- `ObjectSchema s`

#### Methods / Constructors

- **method** `String getSchemaName()`  
  _public_
- **method** `new ObjectSchema()`
- **method** `new ObjectSchema()`
- **ctor** `put("_CombatConfig", combatConfig)`
- **ctor** `put("_InteractionVars", interactionVars)`
- **method** `new SchemaGenerator()`
- **ctor** `setAdditionalProperties(childSchema)`
- **ctor** `setProperties(props)`
- **ctor** `setTitle("BuilderModifier")`
- **ctor** `setTitle("Map")`
- **method** `new StringSchema()`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_

### class `ExpressionHolder`

```java
static class ExpressionHolder
```

#### Fields

- `BuilderExpression expression`  
  _final_
- `BuilderExpression> interfaceMappedExpressions`

#### Methods / Constructors

- **method** `void addInterfaceMappedExpression(String interfaceKey, BuilderExpression expression)`  
  _public_
- **method** `public ExpressionHolder()`
- **method** `public ExpressionHolder(BuilderExpression expression)`
- **ctor** `get(interfaceKey)`
- **method** `BuilderExpression getExpression(@Nullable String interfaceKey)`  
  _public_
- **method** `boolean hasInterfaceMappedExpression(String interfaceKey)`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `put(interfaceKey, expression)`
- **ctor** `this(null)`

