# server/npc/asset/builder/BuilderComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderComponent.java`

## Types

### class `BuilderComponent`

```java
public class BuilderComponent extends BuilderBase<T> /* */
```

#### Fields

- `Class<T> classType`  
  _final_
- `BuilderObjectReferenceHelper<T> content`  
  _final_
- `return null`
- `return null`
- `return null`
- `Schema> props`
- `ObjectSchema s`
- `return this`
- `return true`

#### Methods / Constructors

- **method** `T build(@Nonnull BuilderSupport builderSupport)`  
  _public_
- **ctor** `build(builderSupport)`
- **method** `public BuilderComponent(Class<T> classType)`
- **method** `boolean canRequireFeature()`  
  _public_
- **method** `Class<T> category()`  
  _public_
- **method** `BuilderDescriptorState getBuilderDescriptorState()`  
  _public_
- **method** `String getLongDescription()`  
  _public_
- **ctor** `getProperties()`
- **method** `String getShortDescription()`  
  _public_
- **method** `boolean isEnabled(ExecutionContext context)`  
  _public_
- **method** `Builder<T> readConfig(@Nonnull JsonElement data)`  
  _public_
- **ctor** `requireObject(data, "Content", this.content, null, null, null, this.validationHelper)`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_
- **ctor** `toSchema(context)`
- **method** `boolean validate(String configName, @Nonnull NPCLoadTimeValidationHelper validationHelper, @Nonnull ExecutionContext context, Scope globalScope, @Nonnull List<String> errors)`  
  _public_
- **ctor** `validate(configName, validationHelper, this.builderManager, context, globalScope, errors)`

