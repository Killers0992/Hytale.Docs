# server/core/modules/entity/tracker/EntityTrackerSystems$RemoveVisibleComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/EntityTrackerSystems$RemoveVisibleComponent.java`

## Types

### class `RemoveVisibleComponent`

```java
public class RemoveVisibleComponent extends HolderSystem<EntityStore> /* */
```

#### Fields

- `EntityTrackerSystems.Visible> componentType`

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `removeComponent(this.componentType)`
- **method** `public RemoveVisibleComponent(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`

