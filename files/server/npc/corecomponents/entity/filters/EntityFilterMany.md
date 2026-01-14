# server/npc/corecomponents/entity/filters/EntityFilterMany.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterMany.java`

## Types

### class `EntityFilterMany`

```java
abstract class EntityFilterMany extends EntityFilterBase implements IAnnotatedComponentCollection
```

#### Fields

- `int cost`  
  _final_
- `int cost`
- `IEntityFilter[] filters`  
  _final_
- `int i`
- `int i`

#### Methods / Constructors

- **method** `int componentCount()`  
  _public_
- **method** `int cost()`  
  _public_
- **method** `public EntityFilterMany(@Nonnull List<IEntityFilter> filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **ctor** `for(IEntityFilter filter : this.filters)`
- **method** `IAnnotatedComponent getComponent(int index)`  
  _public_
- **method** `new IllegalArgumentException("Filter list can't be null")`
- **method** `new IllegalArgumentException("Filter cannot be null in filter list")`
- **method** `void loaded(Role role)`  
  _public_
- **ctor** `loaded(role)`
- **method** `void motionControllerChanged(@Nullable Ref<EntityStore> ref, @Nonnull NPCEntity npcComponent, MotionController motionController, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `motionControllerChanged(ref, npcComponent, motionController, componentAccessor)`
- **ctor** `prioritiseFilters(this.filters)`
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
- **ctor** `toArray(x$0 -> new IEntityFilter[x$0])`
- **method** `void unloaded(Role role)`  
  _public_
- **ctor** `unloaded(role)`

