# server/core/modules/entityui/UIComponentSystems$Setup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entityui/UIComponentSystems$Setup.java`

## Types

### class `Setup`

```java
public class Setup extends HolderSystem<EntityStore> /* */
```

#### Fields

- `UIComponentList components`
- `UIComponentList> uiComponentListComponentType`

#### Methods / Constructors

- **ctor** `ensureAndGetComponent(this.uiComponentListComponentType)`
- **ctor** `getComponent(this.uiComponentListComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(components == null)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public Setup(ComponentType<EntityStore, UIComponentList> uiComponentListType)`
- **ctor** `update()`

