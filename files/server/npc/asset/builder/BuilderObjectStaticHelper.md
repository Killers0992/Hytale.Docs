# server/npc/asset/builder/BuilderObjectStaticHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderObjectStaticHelper.java`

## Types

### class `BuilderObjectStaticHelper`

```java
public class BuilderObjectStaticHelper extends BuilderObjectReferenceHelper<T> /* */
```

#### Methods / Constructors

- **ctor** `build(null)`
- **method** `public BuilderObjectStaticHelper(Class<?> classType, BuilderContext owner)`
- **method** `void readConfig(@Nonnull JsonElement data, @Nonnull BuilderManager builderManager, @Nonnull BuilderParameters builderParameters, @Nonnull BuilderValidationHelper builderValidationHelper)`  
  _public_
- **ctor** `readConfig(data, builderManager, builderParameters, builderValidationHelper)`
- **method** `void setFileReference(StringHolder holder, JsonObject jsonObject, BuilderManager builderManager)`  
  _protected_
- **method** `void setInternalReference(StringHolder holder, InternalReferenceResolver referenceResolver)`  
  _protected_
- **method** `T staticBuild(@Nonnull BuilderManager manager)`  
  _public_
- **ctor** `super(classType, owner)`

