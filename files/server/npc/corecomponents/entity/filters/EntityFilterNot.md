# server/npc/corecomponents/entity/filters/EntityFilterNot.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterNot.java`

## Types

### class `EntityFilterNot`

```java
public class EntityFilterNot extends EntityFilterBase implements IAnnotatedComponentCollection
```

#### Fields

- `IEntityFilter filter`  
  _final_

#### Methods / Constructors

- **method** `int componentCount()`  
  _public_
- **method** `int cost()`  
  _public_
- **ctor** `cost()`
- **method** `public EntityFilterNot(IEntityFilter filter)`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **method** `new IndexOutOfBoundsException()`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `matchesEntity(ref, targetRef, role, store)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **method** `void registerWithSupport(Role role)`  
  _public_
- **ctor** `registerWithSupport(role)`
- **method** `void removed(Role role)`  
  _public_
- **ctor** `removed(role)`
- **method** `void setContext(IAnnotatedComponent parent, int index)`  
  _public_
- **ctor** `setContext(parent, index)`
- **method** `void spawned(Role role)`  
  _public_
- **ctor** `spawned(role)`
- **method** `void teleported(Role role, World from, World to)`  
  _public_
- **ctor** `teleported(role, from, to)`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`

