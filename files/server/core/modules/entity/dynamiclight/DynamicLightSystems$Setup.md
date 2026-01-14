# server/core/modules/entity/dynamiclight/DynamicLightSystems$Setup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/dynamiclight/DynamicLightSystems$Setup.java`

## Types

### class `Setup`

```java
public class Setup extends HolderSystem<EntityStore>
```

#### Fields

- `DynamicLight> dynamicLightComponentType`
- `PersistentDynamicLight> persistentDynamicLightComponentType`
- `PersistentDynamicLight persistentLight`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **ctor** `getComponent(this.persistentDynamicLightComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

